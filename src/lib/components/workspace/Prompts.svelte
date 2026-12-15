<script lang="ts">
	import { withListFocus } from '$lib/utils/listFocus';
	import type { WorkspaceContext } from '$lib/types';
	import { getPageContext } from '$lib/utils/page';
	const { goto } = getPageContext();

	import CommentsDropdown from '$lib/components/comments/CommentsDropdown.svelte';
	import type { CommentsRequest } from '$lib/components/comments/CommentsPanel.svelte';
	let listElement: HTMLElement;
	let searchInput: HTMLInputElement;
	let comments: CommentsRequest | null = null;
	import WorkspaceAccessModal from './common/WorkspaceAccessModal.svelte';
	let accessModal: WorkspaceAccessModal;
	import dayjs from 'dayjs';
	import relativeTime from 'dayjs/plugin/relativeTime';
	import { toast } from 'svelte-sonner';
	import fileSaver from 'file-saver';
	const { saveAs } = fileSaver;

	dayjs.extend(relativeTime);

	import { onMount, getContext, onDestroy } from 'svelte';
	import type { Writable } from 'svelte/store';
	import type { i18n as i18nType } from 'i18next';
	import { WEBUI_NAME, config, user } from '$lib/stores';
	import { COMMUNITY_ORIGINS } from '$lib/constants';

	import {
		createNewPrompt,
		deletePromptById,
		togglePromptById,
		getPromptItems,
		getPromptOwners,
		getPromptTags,
		getPrompts
	} from '$lib/apis/prompts';
	import { capitalizeFirstLetter, slugify, copyToClipboard } from '$lib/utils';

	import PromptMenu from './Prompts/PromptMenu.svelte';
	import EllipsisHorizontal from '../icons/EllipsisHorizontal.svelte';
	import Clipboard from '../icons/Clipboard.svelte';
	import Check from '../icons/Check.svelte';
	import DeleteConfirmDialog from '$lib/components/common/ConfirmDialog.svelte';
	import Modal from '../common/Modal.svelte';
	import PromptEditor from './Prompts/PromptEditor.svelte';
	import Icon from '$lib/components/chat/FileNav/Icon.svelte';
	import Spinner from '../common/Spinner.svelte';
	import Tooltip from '../common/Tooltip.svelte';
	import FilterMenu, {
		workspaceSections,
		type WorkspaceFilters
	} from '$lib/components/workspace/common/FilterMenu.svelte';
	import FilterChips from '$lib/components/workspace/common/FilterChips.svelte';
	import SplitCreateButton from '$lib/components/common/SplitCreateButton.svelte';
	import ProfilePreview from '$lib/components/channel/Messages/Message/ProfilePreview.svelte';
	import ProfileImage from '$lib/components/chat/Messages/ProfileImage.svelte';
	import XMark from '../icons/XMark.svelte';
	import Minus from '../icons/Minus.svelte';
	import Download from '../icons/Download.svelte';
	import CheckCircle from '../icons/CheckCircle.svelte';
	import GarbageBin from '../icons/GarbageBin.svelte';
	import CommunityDiscover from './common/CommunityDiscover.svelte';
	import Badge from '$lib/components/common/Badge.svelte';
	import Switch from '../common/Switch.svelte';
	import Pagination from '../common/Pagination.svelte';
	import ChevronDown from '../icons/ChevronDown.svelte';
	import ChevronUp from '../icons/ChevronUp.svelte';

	type PromptDraft = {
		id?: string;
		name: string;
		command: string;
		content: string;
		tags: string[];
		access_grants: any[];
		commit_message?: string;
		is_production?: boolean;
	};

	export let showCreateOnMount = false;
	export let createModalCloseHref = '';

	let shiftKey = false;

	const i18n = getContext<Writable<i18nType>>('i18n');
	const { workspaceCounts } = getContext<WorkspaceContext>('workspace');
	let promptsImportInputElement: HTMLInputElement;
	let loaded = false;

	let importFiles = null;
	let query = '';
	let searchDebounceTimer: ReturnType<typeof setTimeout>;
	let searchController: AbortController;

	let prompts = null;
	let tags = [];
	let total = null;

	let showDeleteConfirm = false;
	let showCreateModal = false;
	let createPrompt: PromptDraft | null = null;
	let deletePrompt = null;

	let selectedPromptIds = new Set<string>();
	let selectionAnchor: string | null = null;
	let selectionBusy = false;
	let showDeleteSelectedConfirm = false;
	let deleteSelectedIds: string[] = [];

	let owners: { id: string; name: string }[] = [];
	let filters: WorkspaceFilters = { viewOption: '', permission: '', owners: [], tags: [] };
	let filterMenu: FilterMenu;
	$: filterSections = workspaceSections($i18n, $user?.id, filters, owners, tags, (change) => {
		filters = { ...filters, ...change };
		page = 1;
	});
	let copiedId: string | null = null;
	$: hasFilters = Boolean(
		query ||
		filters.viewOption ||
		filters.permission ||
		filters.owners.length ||
		filters.tags.length
	);

	let sortKey = 'updated_at';
	let sortDirection = 'desc';
	let openPromptMenuId: string | null = null;

	let page = 1;

	$: createActions = [
		{
			id: 'prompts-new',
			label: $i18n.t('Create'),
			onClick: () => {
				createPrompt = null;
				showCreateModal = true;
			}
		},
		{
			id: 'prompts-import',
			label: $i18n.t('Import JSON'),
			onClick: () => promptsImportInputElement?.click(),
			visible: $user?.role === 'admin' || $user?.permissions?.workspace?.prompts_import
		},
		{
			id: 'prompts-export',
			label: $i18n.t('Export JSON'),
			onClick: async () => {
				const _prompts = await getPrompts(localStorage.token).catch((error) => {
					toast.error(`${error}`);
					return null;
				});
				if (!_prompts) {
					return;
				}
				let blob = new Blob([JSON.stringify(_prompts)], {
					type: 'application/json'
				});
				saveAs(blob, `prompts-export-${Date.now()}.json`);
			},
			visible: $user?.role === 'admin' || $user?.permissions?.workspace?.prompts_export
		}
	];

	const handleSearchInput = () => {
		searchController?.abort();
		clearTimeout(searchDebounceTimer);
		searchDebounceTimer = setTimeout(() => {
			if (page !== 1) {
				page = 1;
			} else {
				getPromptList();
			}
		}, 300);
	};

	// Immediate response to page/filter changes
	$: if (
		loaded &&
		page &&
		filters !== undefined &&
		sortKey !== undefined &&
		sortDirection !== undefined
	) {
		getPromptList();
	}

	const setSortKey = (key: string) => {
		if (sortKey === key) {
			sortDirection = sortDirection === 'asc' ? 'desc' : 'asc';
		} else {
			sortKey = key;
			sortDirection = key === 'updated_at' ? 'desc' : 'asc';
		}
		page = 1;
	};

	const openPrompt = (prompt) => {
		goto(`/workspace/prompts/${prompt.id}`);
	};

	const shouldIgnoreRowClick = (target: EventTarget | null) => {
		return target instanceof Element && !!target.closest('button, a, input, [role="menu"]');
	};

	const getPromptList = async () => {
		if (!loaded) return;

		clearTimeout(searchDebounceTimer);
		searchController?.abort();
		searchController = new AbortController();
		const { signal } = searchController;

		try {
			const res = await getPromptItems(
				localStorage.token,
				query,
				filters.viewOption,
				filters.tags,
				sortKey,
				sortDirection,
				page,
				signal,
				filters.owners,
				filters.permission
			).catch((error) => {
				if (!signal.aborted) toast.error(`${error}`);
				return null;
			});

			if (signal.aborted) return;

			if (res) {
				prompts = res.items;
				total = res.total;
				selectedPromptIds = new Set(
					[...selectedPromptIds].filter((id) => prompts.some((p) => p.id === id))
				);
				workspaceCounts.update((counts) => ({ ...counts, prompts: total }));

				// get tags and owners
				const [fetchedTags, fetchedOwners] = await Promise.all([
					getPromptTags(localStorage.token).catch((error) => {
						if (!signal.aborted) toast.error(`${error}`);
						return [];
					}),
					getPromptOwners(localStorage.token).catch(() => owners)
				]);
				if (!signal.aborted) {
					tags = fetchedTags;
					owners = fetchedOwners;
				}
			}
		} catch (err) {
			console.error(err);
		}
	};

	const shareHandler = async (prompt) => {
		// LICENSE covers this Open WebUI Community wordmark.
		// Do not alter, remove, obscure, or replace it except as LICENSE permits:
		// https://docs.openwebui.com/license.
		toast.success($i18n.t('Redirecting you to Open WebUI Community'));

		const url = 'https://openwebui.com';

		const tab = await window.open(`${url}/prompts/create`, '_blank');
		window.addEventListener(
			'message',
			(event) => {
				if (event.origin !== url) return;
				if (event.data === 'loaded') {
					tab.postMessage(JSON.stringify(prompt), '*');
				}
			},
			false
		);
	};

	const toPromptDraft = (prompt: any): PromptDraft => ({
		name: prompt.name || prompt.title || 'Prompt',
		command: prompt.command || '',
		content: prompt.content || '',
		tags: prompt.tags || [],
		access_grants: prompt.access_grants !== undefined ? prompt.access_grants : []
	});

	const openCreateModal = (prompt: PromptDraft | null = null) => {
		createPrompt = prompt;
		showCreateModal = true;
	};

	const closeCreateModal = async () => {
		showCreateModal = false;
		createPrompt = null;

		if (createModalCloseHref) {
			await goto(createModalCloseHref);
		}
	};

	const createPromptHandler = async (prompt: PromptDraft) => {
		const res = await createNewPrompt(localStorage.token, prompt);

		if (res) {
			toast.success($i18n.t('Prompt created successfully'));
			page = 1;
			await getPromptList();
			await closeCreateModal();
		}
		return res;
	};

	const cloneHandler = async (prompt) => {
		const clonedPrompt = { ...prompt };

		clonedPrompt.name = `${clonedPrompt.name} (Clone)`;
		const baseCommand = clonedPrompt.command.startsWith('/')
			? clonedPrompt.command.substring(1)
			: clonedPrompt.command;
		clonedPrompt.command = slugify(`${baseCommand} clone`);

		openCreateModal(toPromptDraft(clonedPrompt));
	};

	const exportHandler = async (prompt) => {
		let blob = new Blob([JSON.stringify([prompt])], {
			type: 'application/json'
		});
		saveAs(blob, `prompt-export-${Date.now()}.json`);
	};

	const copyHandler = async (prompt) => {
		const res = await copyToClipboard(prompt.content);
		if (res) {
			toast.success($i18n.t('Copied to clipboard'));
			copiedId = prompt.command;
			setTimeout(() => {
				copiedId = null;
			}, 2000);
		}
	};

	const selectPrompt = (id: string, shift = false) => {
		if (selectionBusy) return;
		const visible = (prompts ?? []).filter((p) => p.write_access).map((p) => p.id);
		const index = visible.indexOf(id);
		if (index < 0) return;
		const next = new Set([...selectedPromptIds].filter((id) => visible.includes(id)));
		const remove = next.has(id);
		const start = selectionAnchor === null ? -1 : visible.indexOf(selectionAnchor);
		if (shift && !remove && start >= 0) {
			for (const id of visible.slice(Math.min(start, index), Math.max(start, index) + 1)) {
				next.add(id);
			}
		} else if (remove) {
			next.delete(id);
		} else {
			next.add(id);
		}
		if (!shift || start < 0) selectionAnchor = id;
		selectedPromptIds = next;
	};

	const applyToSelected = async (action: (list) => Promise<void>) => {
		if (selectionBusy) return;
		selectionBusy = true;
		try {
			await action((prompts ?? []).filter((item) => selectedPromptIds.has(item.id)));
		} catch (error) {
			toast.error(`${error}`);
		} finally {
			selectionBusy = false;
		}
	};

	const setPromptsActive = async (list, active: boolean) => {
		await Promise.all(
			list
				.filter((prompt) => (prompt.is_active ?? true) !== active)
				.map((prompt) => togglePromptById(localStorage.token, prompt.id))
		);
		await getPromptList();
	};

	const exportPrompts = async (list) => {
		saveAs(
			new Blob([JSON.stringify(list)], { type: 'application/json' }),
			`prompts-export-${Date.now()}.json`
		);
	};

	const clearSelection = () => {
		if (selectionBusy) return;
		selectedPromptIds = new Set();
		selectionAnchor = null;
	};

	const deleteSelectedPrompts = async (ids: string[]) => {
		if (selectionBusy || ids.length === 0) return;
		selectionBusy = true;
		const succeeded = new Set<string>();
		try {
			for (const id of ids) {
				const res = await deletePromptById(localStorage.token, id).catch((error) => {
					console.error(error);
					return null;
				});
				if (res) succeeded.add(id);
			}
			selectedPromptIds = new Set([...selectedPromptIds].filter((id) => !succeeded.has(id)));
			if (succeeded.size > 0) {
				toast.success($i18n.t('{{count}} prompts deleted.', { count: succeeded.size }));
			}
			if (succeeded.size < ids.length) {
				toast.error(
					$i18n.t('{{count}} prompts could not be deleted.', { count: ids.length - succeeded.size })
				);
			}
		} finally {
			selectionBusy = false;
		}
		page = 1;
		await getPromptList();
	};

	const deleteHandler = async (prompt) => {
		const command = prompt.command;

		const res = await deletePromptById(localStorage.token, prompt.id).catch((err) => {
			toast.error(err);
			return null;
		});

		if (res) {
			toast.success($i18n.t(`Deleted {{name}}`, { name: command }));
		}

		page = 1;
		await getPromptList();
	};

	onMount(async () => {
		filters = { ...filters, viewOption: localStorage?.workspaceViewOption || '' };
		loaded = true;

		const onMessage = async (event: MessageEvent) => {
			if (!COMMUNITY_ORIGINS.includes(event.origin)) {
				return;
			}

			openCreateModal(toPromptDraft(JSON.parse(event.data)));
		};

		window.addEventListener('message', onMessage);

		if (window.opener ?? false) {
			window.opener.postMessage('loaded', '*');
		}

		if (sessionStorage.prompt) {
			const prompt = JSON.parse(sessionStorage.prompt);
			sessionStorage.removeItem('prompt');
			openCreateModal(toPromptDraft(prompt));
		} else if (showCreateOnMount) {
			openCreateModal();
		}

		let keyboardFocusedElement: Element | null = null;
		const onFocusIn = (event: FocusEvent) => {
			const target = event.target as Element;
			keyboardFocusedElement = target.matches(':focus-visible:not(input, textarea)')
				? target
				: null;
		};

		const onKeyDown = (event: KeyboardEvent) => {
			if (event.key === 'Shift' && document.activeElement !== keyboardFocusedElement) {
				shiftKey = true;
			}
		};

		const onKeyUp = (event: KeyboardEvent) => {
			if (event.key === 'Shift') {
				shiftKey = false;
			}
		};

		const onBlur = () => {
			shiftKey = false;
		};

		window.addEventListener('focusin', onFocusIn);
		window.addEventListener('keydown', onKeyDown);
		window.addEventListener('keyup', onKeyUp);
		window.addEventListener('blur', onBlur);

		return () => {
			clearTimeout(searchDebounceTimer);
			window.removeEventListener('message', onMessage);
			window.removeEventListener('focusin', onFocusIn);
			window.removeEventListener('keydown', onKeyDown);
			window.removeEventListener('keyup', onKeyUp);
			window.removeEventListener('blur', onBlur);
		};
	});

	onDestroy(() => {
		searchController?.abort();
		clearTimeout(searchDebounceTimer);
	});
	import PageTitle from '$lib/components/common/PageTitle.svelte';
</script>

<WorkspaceAccessModal bind:this={accessModal} resourceType="prompts" onUpdated={getPromptList} />

<!-- LICENSE covers this Open WebUI browser-title identifier.
	Do not alter, remove, obscure, or replace it except as LICENSE permits:
	https://docs.openwebui.com/license. -->
<PageTitle title={$i18n.t('Prompts') + ' / ' + $WEBUI_NAME} />

<h1 class="sr-only">{$i18n.t('Prompts')}</h1>

<svelte:window
	on:keydown={(event) => {
		if (
			event.key === 'Escape' &&
			!event.isComposing &&
			selectedPromptIds.size > 0 &&
			document.getElementsByClassName('modal').length === 0 &&
			!(
				event.target instanceof Element &&
				event.target.closest('[role="menu"], [role="listbox"], [data-dropdown]')
			)
		) {
			event.preventDefault();
			clearSelection();
		}
	}}
/>

{#if loaded && prompts !== null}
	<DeleteConfirmDialog
		bind:show={showDeleteConfirm}
		title={$i18n.t('Delete prompt?')}
		on:confirm={() => withListFocus(listElement, deletePrompt, deleteHandler)}
	>
		<div class=" text-sm text-base-500 truncate">
			{$i18n.t('This will delete')} <span class="  font-normal">{deletePrompt.command}</span>.
		</div>
	</DeleteConfirmDialog>

	<DeleteConfirmDialog
		bind:show={showDeleteSelectedConfirm}
		title={$i18n.t('Delete {{count}} prompts?', { count: deleteSelectedIds.length })}
		confirmLabel={$i18n.t('Delete')}
		on:confirm={() => deleteSelectedPrompts(deleteSelectedIds)}
	/>

	<Modal
		bind:show={showCreateModal}
		size="full"
		ariaLabel={createPrompt !== null ? $i18n.t('Clone Prompt') : $i18n.t('Create Prompt')}
		className="!w-[calc(100vw-2rem)] sm:!w-[calc(100vw-3rem)] lg:!w-[calc(100vw-4rem)] !max-w-[80rem] h-[min(54rem,calc(100dvh-4rem))] max-h-[calc(100dvh-4rem)] flex flex-col bg-base-0 dark:bg-base-900 rounded-3xl"
	>
		{#key createPrompt}
			<PromptEditor
				modal={true}
				prompt={createPrompt}
				clone={createPrompt !== null}
				onSubmit={createPromptHandler}
				onCancel={() => {
					closeCreateModal();
				}}
			/>
		{/key}
	</Modal>

	<input
		id="prompts-import-input"
		bind:this={promptsImportInputElement}
		bind:files={importFiles}
		type="file"
		accept=".json"
		hidden
		on:change={() => {
			console.log(importFiles);
			if (!importFiles || importFiles.length === 0) return;

			const reader = new FileReader();
			reader.onload = async (event) => {
				try {
					const savedPrompts = JSON.parse(event.target.result);
					console.log(savedPrompts);

					for (const prompt of savedPrompts) {
						await createNewPrompt(localStorage.token, {
							command: prompt.command,
							name: prompt.name,
							content: prompt.content,
							tags: prompt.tags
						}).catch((error) => {
							toast.error(typeof error === 'string' ? error : JSON.stringify(error));
							return null;
						});
					}

					page = 1;
					await getPromptList();
				} catch {
					toast.error($i18n.t('Invalid JSON file'));
				} finally {
					importFiles = null;
					promptsImportInputElement.value = '';
				}
			};

			reader.readAsText(importFiles[0]);
		}}
	/>

	<div bind:this={listElement} class="space-y-0">
		<div class="flex h-8 w-full items-center gap-2 pb-1">
			<div class="sr-only" aria-live="polite" aria-atomic="true">
				{#if hasFilters && total !== null}
					{total === 0
						? $i18n.t('No prompts found')
						: total === 1
							? $i18n.t('1 item')
							: $i18n.t('{{count}} items', { count: total })}
				{/if}
			</div>
			<!-- The same search as the Tasks and Chats lists. -->
			<label
				class="flex h-full min-w-0 flex-1 items-center gap-2 px-1 text-base-400 dark:text-base-500"
			>
				<Icon name="search" class="size-3.5 shrink-0" />
				<input
					bind:this={searchInput}
					class="min-w-0 flex-1 bg-transparent text-[0.8125rem] text-base-800 outline-hidden placeholder:text-base-400 dark:text-base-100 dark:placeholder:text-base-500"
					data-focus-fallback
					bind:value={query}
					on:input={handleSearchInput}
					aria-label={$i18n.t('Search Prompts')}
					placeholder={$i18n.t('Search Prompts')}
				/>
				{#if query}
					<button
						type="button"
						class="flex size-4 shrink-0 items-center justify-center rounded-full hover:text-base-700 dark:hover:text-base-200"
						aria-label={$i18n.t('Clear search')}
						on:mousedown|preventDefault
						on:click={() => {
							query = '';
							handleSearchInput();
							searchInput?.focus();
						}}
					>
						<XMark className="size-3" strokeWidth="2" />
					</button>
				{/if}
			</label>

			<div class="flex shrink-0 items-center gap-1">
				<FilterMenu bind:this={filterMenu} sections={filterSections} />
				<SplitCreateButton actions={createActions} />
			</div>
		</div>

		<FilterChips
			sections={filterSections}
			onOpen={() => filterMenu?.open()}
			onClear={() => filterMenu?.focus()}
		/>

		{#if prompts === null}
			<div class="w-full h-full flex justify-center items-center my-16 mb-24">
				<Spinner className="size-5" />
			</div>
		{:else if (prompts ?? []).length !== 0}
			<div class="@container">
				<div
					class="grid grid-cols-[minmax(0,1fr)_9rem_8rem_9.5rem] items-center gap-x-4 px-2 @max-[48rem]:grid-cols-[minmax(0,1fr)_7rem_9.5rem] @max-[48rem]:gap-x-3 @max-[36rem]:grid-cols-[minmax(0,1fr)_9.5rem] @max-[36rem]:gap-x-2 min-h-6 text-xs text-base-500 dark:text-base-400"
				>
					<button
						class="flex min-w-0 flex-1 items-center gap-1 py-0.5 text-start"
						type="button"
						on:click={() => setSortKey('name')}
					>
						{$i18n.t('Name')}
						{#if sortKey === 'name'}
							{#if sortDirection === 'asc'}
								<ChevronUp className="size-2" />
							{:else}
								<ChevronDown className="size-2" />
							{/if}
						{/if}
					</button>

					<div class="@max-[48rem]:hidden">{$i18n.t('Owner')}</div>

					<button
						class="@max-[36rem]:hidden flex min-w-0 items-center gap-1 py-0.5 text-start"
						type="button"
						on:click={() => setSortKey('updated_at')}
					>
						{$i18n.t('Updated at')}
						{#if sortKey === 'updated_at'}
							{#if sortDirection === 'asc'}
								<ChevronUp className="size-2" />
							{:else}
								<ChevronDown className="size-2" />
							{/if}
						{/if}
					</button>
					<span class="sr-only">{$i18n.t('Actions')}</span>
				</div>

				<div class="grid gap-y-0.5">
					{#each prompts as prompt (prompt.id)}
						<div
							class="grid grid-cols-[minmax(0,1fr)_9rem_8rem_9.5rem] items-center gap-x-4 px-2 @max-[48rem]:grid-cols-[minmax(0,1fr)_7rem_9.5rem] @max-[48rem]:gap-x-3 @max-[36rem]:grid-cols-[minmax(0,1fr)_9.5rem] @max-[36rem]:gap-x-2 min-h-12 rounded-lg py-1.5 hover:bg-base-1000/[0.03] dark:hover:bg-base-0/[0.03] group cursor-pointer text-start {selectedPromptIds.has(
								prompt.id
							)
								? 'bg-base-1000/[0.03] dark:bg-base-0/[0.03]'
								: ''} {shiftKey || selectedPromptIds.size > 0 ? 'select-none' : ''}"
							role="presentation"
							on:mousedown={(e) => {
								if (e.shiftKey) e.preventDefault();
							}}
							on:click={(e) => {
								if (shouldIgnoreRowClick(e.target)) return;
								if (!e.metaKey && !e.ctrlKey && !e.altKey) {
									if (e.shiftKey || selectedPromptIds.size > 0) {
										selectPrompt(prompt.id, e.shiftKey);
										return;
									}
									if (!selectionBusy) selectionAnchor = prompt.id;
								}
								openPrompt(prompt);
							}}
						>
							<div class="flex min-w-0 flex-1 items-center gap-1 overflow-hidden">
								{#if selectedPromptIds.size > 0}
									<button
										type="button"
										role="checkbox"
										aria-checked={selectedPromptIds.has(prompt.id)}
										disabled={selectionBusy || !prompt.write_access}
										aria-label={$i18n.t('Select {{name}}', { name: prompt.name })}
										class="me-1.5 flex size-3.5 shrink-0 self-center items-center justify-center rounded border disabled:opacity-40 {selectedPromptIds.has(
											prompt.id
										)
											? 'border-base-900 bg-base-900 text-base-0 dark:border-base-200 dark:bg-base-200 dark:text-base-900'
											: 'border-base-300 dark:border-base-600'}"
										on:click|stopPropagation={(event) => selectPrompt(prompt.id, event.shiftKey)}
									>
										{#if selectedPromptIds.has(prompt.id)}<Check
												className="size-2.5"
												strokeWidth="2"
											/>{/if}
									</button>
								{/if}
								<div class="flex min-w-0 flex-1 flex-col overflow-hidden">
									<div class="flex min-w-0 items-center gap-2 overflow-hidden">
										<div class="flex min-w-0 flex-1 items-center gap-2 overflow-hidden">
											<Tooltip content={prompt.name} className="min-w-0" placement="top-start">
												<a
													href={`/workspace/prompts/${prompt.id}`}
													on:click={(e) => {
														if (
															!e.metaKey &&
															!e.ctrlKey &&
															!e.altKey &&
															(e.shiftKey || selectedPromptIds.size > 0)
														) {
															e.preventDefault();
															selectPrompt(prompt.id, e.shiftKey);
														}
													}}
													class="focus-ring block truncate rounded text-[0.8125rem] leading-5 text-base-800 group-hover:underline focus-visible:underline dark:text-base-200"
													>{prompt.name}</a
												>
											</Tooltip>
											{#if !prompt.write_access}
												<Badge type="subtle" content={$i18n.t('Read Only')} />
											{/if}
										</div>
									</div>

									<div class="mt-0.5 min-w-0">
										{#if prompt.content}
											<Tooltip content={prompt.content} className="min-w-0" placement="top-start">
												<div class="truncate text-xs leading-4 text-base-500 dark:text-base-400">
													{prompt.content}
												</div>
											</Tooltip>
										{/if}
									</div>
								</div>
							</div>

							<div
								class="@max-[48rem]:hidden min-w-0 text-xs text-base-600 dark:text-base-400 {shiftKey ||
								selectedPromptIds.size > 0
									? 'pointer-events-none'
									: ''}"
							>
								<ProfilePreview
									user={prompt?.user ?? null}
									side="bottom"
									className="w-full min-w-0"
								>
									<span class="flex w-full min-w-0 items-center gap-2">
										<ProfileImage
											src={prompt?.user?.id
												? `/api/v1/users/${prompt.user.id}/profile/image`
												: '/user.png'}
											className="size-5 shrink-0 rounded-full!"
										/>
										<span class="min-w-0 truncate">
											{capitalizeFirstLetter(
												prompt?.user?.name ?? prompt?.user?.email ?? $i18n.t('Deleted User')
											)}
										</span>
									</span>
								</ProfilePreview>
							</div>
							<Tooltip
								content={dayjs((prompt.updated_at ?? prompt.created_at) * 1000)
									.locale($i18n.language)
									.format('LLLL')}
								className="@max-[36rem]:hidden min-w-0"
							>
								<div class="shrink-0 truncate text-xs leading-5 text-base-500 dark:text-base-400">
									{dayjs((prompt.updated_at ?? prompt.created_at) * 1000)
										.locale($i18n.language)
										.fromNow()}
								</div>
							</Tooltip>
							<div class="flex min-w-0 items-center justify-end gap-1.5">
								<div class="flex shrink-0 flex-row items-center gap-1.5 self-center">
									{#if shiftKey && selectedPromptIds.size === 0}
										<Tooltip content={$i18n.t('Delete')}>
											<button
												class="flex size-6 items-center justify-center rounded-lg text-base-400 transition dark:text-base-500 disabled:opacity-50 disabled:cursor-not-allowed"
												type="button"
												aria-label={$i18n.t('Delete')}
												disabled={!prompt.write_access}
												on:click={(e) => {
													e.preventDefault();
													e.stopPropagation();
													deleteHandler(prompt);
												}}
											>
												<GarbageBin className="size-4" />
											</button>
										</Tooltip>
									{:else}
										<div class="flex shrink-0 flex-row items-center gap-1.5 self-center">
											<Tooltip content={$i18n.t('Copy Prompt')}>
												<button
													class="flex size-6 items-center justify-center rounded-lg text-base-400 transition dark:text-base-500"
													type="button"
													aria-label={$i18n.t('Copy Prompt')}
													on:click={(e) => {
														e.preventDefault();
														e.stopPropagation();
														copyHandler(prompt);
													}}
												>
													{#if copiedId === prompt.command}
														<Check className="size-4" strokeWidth="1.5" />
													{:else}
														<Clipboard className="size-4" strokeWidth="1.5" />
													{/if}
												</button>
											</Tooltip>

											<CommentsDropdown
												bind:view={comments}
												showResource
												className="flex size-6 shrink-0 items-center justify-center rounded-lg text-base-400 transition dark:text-base-500"
												resource={{ resource_type: 'prompt', resource_id: prompt.id }}
											/>
											<PromptMenu
												onComment={(request) => (comments = request)}
												resourceId={prompt.id}
												accessHandler={$user?.permissions?.sharing?.prompts ||
												$user?.role === 'admin'
													? () => accessModal.open(prompt.id)
													: null}
												writeAccess={prompt.write_access}
												show={openPromptMenuId === prompt.id}
												editHandler={() => {
													goto(`/workspace/prompts/${prompt.id}`);
												}}
												shareHandler={() => {
													shareHandler(prompt);
												}}
												cloneHandler={() => {
													cloneHandler(prompt);
												}}
												exportHandler={() => {
													exportHandler(prompt);
												}}
												deleteHandler={async () => {
													deletePrompt = prompt;
													showDeleteConfirm = true;
												}}
												onClose={() => {
													openPromptMenuId = null;
												}}
											>
												<button
													class="flex size-6 items-center justify-center rounded-lg text-base-400 transition dark:text-base-500"
													type="button"
													data-focus-row={prompt.id}
													aria-label={$i18n.t('More')}
													on:click={(e) => {
														e.preventDefault();
														e.stopPropagation();
														openPromptMenuId = openPromptMenuId === prompt.id ? null : prompt.id;
													}}
												>
													<EllipsisHorizontal className="size-4" />
												</button>
											</PromptMenu>

											{#if prompt.write_access}
												<div
													class="flex h-6 items-center"
													role="presentation"
													on:click={(e) => {
														e.stopPropagation();
														e.preventDefault();
													}}
												>
													<Tooltip
														content={prompt.is_active !== false
															? $i18n.t('Enabled')
															: $i18n.t('Disabled')}
													>
														<Switch
															bind:state={prompt.is_active}
															ariaLabel={$i18n.t('Enabled')}
															on:change={async () => {
																togglePromptById(localStorage.token, prompt.id);
															}}
														/>
													</Tooltip>
												</div>
											{:else}
												<Switch
													state={prompt.is_active}
													disabled
													tooltip={$i18n.t('Read Only')}
													ariaLabel={`${$i18n.t('Enabled')}: ${prompt.name}`}
												/>
											{/if}
										</div>
									{/if}
								</div>
							</div>
						</div>
					{/each}
				</div>
			</div>

			{#if selectedPromptIds.size > 0}
				<div
					class="sticky bottom-0 z-10 flex items-center justify-between gap-1 bg-base-0 px-2 py-1 text-[0.6875rem] text-base-500 dark:bg-base-900 dark:text-base-400"
					aria-busy={selectionBusy}
				>
					<span role="status"
						>{$i18n.t('{{count}} selected', { count: selectedPromptIds.size })}</span
					>
					<div class="flex items-center gap-0.5">
						<Tooltip content={$i18n.t('Enable')}>
							<button
								type="button"
								aria-label={$i18n.t('Enable')}
								disabled={selectionBusy}
								class="flex size-6 items-center justify-center rounded-md hover:bg-base-100 hover:text-base-900 dark:hover:bg-base-850 dark:hover:text-base-100 disabled:opacity-40"
								on:click={() => applyToSelected((list) => setPromptsActive(list, true))}
							>
								<CheckCircle className="size-3.5" />
							</button>
						</Tooltip>
						<Tooltip content={$i18n.t('Disable')}>
							<button
								type="button"
								aria-label={$i18n.t('Disable')}
								disabled={selectionBusy}
								class="flex size-6 items-center justify-center rounded-md hover:bg-base-100 hover:text-base-900 dark:hover:bg-base-850 dark:hover:text-base-100 disabled:opacity-40"
								on:click={() => applyToSelected((list) => setPromptsActive(list, false))}
							>
								<Minus className="size-3.5" />
							</button>
						</Tooltip>
						<Tooltip content={$i18n.t('Export')}>
							<button
								type="button"
								aria-label={$i18n.t('Export')}
								disabled={selectionBusy}
								class="flex size-6 items-center justify-center rounded-md hover:bg-base-100 hover:text-base-900 dark:hover:bg-base-850 dark:hover:text-base-100 disabled:opacity-40"
								on:click={() => applyToSelected(exportPrompts)}
							>
								<Download className="size-3.5" />
							</button>
						</Tooltip>
						<Tooltip content={$i18n.t('Delete')}>
							<button
								type="button"
								aria-label={$i18n.t('Delete')}
								disabled={selectionBusy}
								class="flex size-6 items-center justify-center rounded-md hover:bg-base-100 hover:text-base-900 dark:hover:bg-base-850 dark:hover:text-base-100 disabled:opacity-40"
								on:click={() => {
									deleteSelectedIds = [...selectedPromptIds];
									showDeleteSelectedConfirm = true;
								}}
							>
								<GarbageBin className="size-3.5" />
							</button>
						</Tooltip>
						<Tooltip content={$i18n.t('Clear selection')}>
							<button
								type="button"
								disabled={selectionBusy}
								class="flex h-6 items-center justify-center rounded-md hover:text-base-900 dark:hover:text-base-100 disabled:opacity-40 text-base-500 dark:text-base-400 px-0"
								aria-label={$i18n.t('Clear selection')}
								on:click={clearSelection}
							>
								<XMark className="size-3.5" strokeWidth="1.7" />
							</button>
						</Tooltip>
					</div>
				</div>
			{/if}

			{#if total > 30}
				<div class="flex justify-center mt-4 mb-2">
					<Pagination bind:page count={total} perPage={30} />
				</div>
			{/if}
		{:else}
			<div class="flex w-full flex-col items-center justify-center py-16 pb-24">
				<div class="max-w-sm text-center text-base-900 dark:text-base-100">
					<div class="mb-1.5 text-sm">
						{hasFilters ? $i18n.t('No prompts found') : $i18n.t('No prompts yet')}
					</div>
					<div class="text-center text-xs leading-5 text-base-500">
						{hasFilters
							? $i18n.t('Try adjusting your search or filter to find what you are looking for.')
							: $i18n.t('Items you create or that are shared with you will appear here.')}
					</div>
				</div>
			</div>
		{/if}
	</div>

	{#if $config?.features.enable_community_sharing}
		<CommunityDiscover
			href="https://openwebui.com/search?type=prompt"
			title={$i18n.t('Discover a prompt')}
			description={$i18n.t('Discover, download, and explore custom prompts')}
		/>
	{/if}
{:else}
	<div class="w-full h-full flex justify-center items-center">
		<Spinner className="size-5" />
	</div>
{/if}
