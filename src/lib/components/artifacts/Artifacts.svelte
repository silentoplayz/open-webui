<script lang="ts">
	import type i18nType from '$lib/i18n';
	import type { AppLayoutContext, LibraryContext } from '$lib/types';
	import { getContext, onDestroy, onMount } from 'svelte';
	import { toast } from 'svelte-sonner';
	import dayjs from '$lib/dayjs';
	import relativeTime from 'dayjs/plugin/relativeTime';

	import { WEBUI_NAME, user } from '$lib/stores';
	import { getPageContext } from '$lib/utils/page';
	import {
		deleteArtifactById,
		getArtifactOwners,
		getArtifactPreviewUrl,
		searchArtifacts,
		type Artifact
	} from '$lib/apis/artifacts';

	import PageTitle from '$lib/components/common/PageTitle.svelte';
	import ConfirmDialog from '$lib/components/common/ConfirmDialog.svelte';
	import Spinner from '$lib/components/common/Spinner.svelte';
	import Tooltip from '$lib/components/common/Tooltip.svelte';
	import Pagination from '$lib/components/common/Pagination.svelte';
	import Dropdown from '$lib/components/common/Dropdown.svelte';
	import DropdownMenu from '$lib/components/common/DropdownMenu.svelte';
	import ProfileImage from '$lib/components/chat/Messages/ProfileImage.svelte';
	import { capitalizeFirstLetter, formatDateDetails, formatShortDate } from '$lib/utils';
	import { groupNotes } from '$lib/components/notes/utils';
	import Icon from '$lib/components/chat/FileNav/Icon.svelte';
	import FilterMenu, {
		workspaceSections,
		type WorkspaceFilters
	} from '$lib/components/workspace/common/FilterMenu.svelte';
	import FilterChips from '$lib/components/workspace/common/FilterChips.svelte';
	import XMark from '$lib/components/icons/XMark.svelte';
	import ChevronUp from '$lib/components/icons/ChevronUp.svelte';
	import ChevronDown from '$lib/components/icons/ChevronDown.svelte';
	import EllipsisHorizontal from '$lib/components/icons/EllipsisHorizontal.svelte';
	import GarbageBin from '$lib/components/icons/GarbageBin.svelte';
	import Check from '$lib/components/icons/Check.svelte';
	import AdjustmentsHorizontal from '$lib/components/icons/AdjustmentsHorizontal.svelte';
	import ArtifactIcon from '$lib/components/icons/Cube.svelte';

	dayjs.extend(relativeTime);

	const i18n: typeof i18nType = getContext('i18n');
	const { goto, active } = getPageContext();
	const { libraryCounts } = getContext<LibraryContext>('library');

	const iconButton =
		'relative flex size-6.5 shrink-0 items-center justify-center rounded-full border border-base-100 bg-base-50/60 text-base-500 transition-colors hover:bg-base-100 hover:text-base-900 aria-expanded:bg-base-100 aria-expanded:text-base-900 dark:border-base-850 dark:bg-base-850/50 dark:text-base-400 dark:hover:bg-base-850 dark:hover:text-base-0 dark:aria-expanded:bg-base-850 dark:aria-expanded:text-base-0';

	// The search endpoint's page size.
	const PER_PAGE = 60;

	let artifacts: Artifact[] | null = null;
	let total = 0;
	let page = 1;
	let query = '';
	let searchInput: HTMLInputElement;
	let searchTimer: ReturnType<typeof setTimeout>;
	let deleteTarget: Artifact | null = null;
	let showDeleteConfirm = false;
	let shiftKey = false;

	let selectedArtifactIds = new Set<string>();
	let selectionAnchor: string | null = null;
	let selectionBusy = false;
	let showDeleteSelectedConfirm = false;
	let deleteSelectedIds: string[] = [];

	// The same filter menu and sortable columns as the Workspace lists; artifacts have no tags.
	let owners: { id: string; name: string }[] = [];
	let filters: WorkspaceFilters = { viewOption: '', permission: '', owners: [], tags: [] };
	let filterMenu: FilterMenu;
	$: filterSections = workspaceSections($i18n, $user?.id, filters, owners, null, (change) => {
		filters = { ...filters, ...change };
		page = 1;
	});
	$: hasFilters = Boolean(
		query || filters.viewOption || filters.permission || filters.owners.length
	);

	// The layout is the note list's own setting, so the Library lists show the same way.
	let displayOption: string | null = localStorage?.noteDisplayOption ?? null;
	const setDisplayOption = (value: string | null) => {
		displayOption = value;
		if (value) localStorage.noteDisplayOption = value;
		else delete localStorage.noteDisplayOption;
	};
	const menuLabel = 'px-2 pt-1.5 pb-0.5 text-xs text-base-400 dark:text-base-500';

	let sortKey: 'name' | 'updated_at' = 'updated_at';
	let sortDirection: 'asc' | 'desc' = 'desc';
	const setSortKey = (key: typeof sortKey) => {
		if (sortKey === key) sortDirection = sortDirection === 'asc' ? 'desc' : 'asc';
		else {
			sortKey = key;
			sortDirection = key === 'updated_at' ? 'desc' : 'asc';
		}
		page = 1;
	};

	// As the note list does: an artifact opens in its own tab beside the list, or here when there are no tabs.
	const appLayout = getContext<AppLayoutContext | undefined>('appLayout');
	const open = (href: string) =>
		appLayout?.openPageTab ? appLayout.openPageTab({ href, label: '' }) : goto(href);

	const load = async () => {
		const res = await searchArtifacts(localStorage.token, {
			query,
			page,
			view_option: filters.viewOption,
			permission: filters.permission,
			owner_ids: filters.owners,
			order_by: sortKey,
			direction: sortDirection
		}).catch((error) => {
			toast.error(`${error}`);
			return null;
		});
		if (res) {
			artifacts = res.items;
			total = res.total;
			if (!hasFilters) libraryCounts.update((counts) => ({ ...counts, artifacts: total }));
			selectedArtifactIds = new Set(
				[...selectedArtifactIds].filter((id) => res.items.some((artifact) => artifact.id === id))
			);

			owners = await getArtifactOwners(localStorage.token).catch(() => owners);
		}
	};

	$: if ($active && page && filters && sortKey && sortDirection) load();

	const onSearch = () => {
		clearTimeout(searchTimer);
		searchTimer = setTimeout(() => (page === 1 ? load() : (page = 1)), 300);
	};

	const remove = async (artifact: Artifact) => {
		const ok = await deleteArtifactById(localStorage.token, artifact.id).catch((error) => {
			toast.error(`${error}`);
			return false;
		});
		if (ok) await load();
	};

	const canDelete = (artifact: Artifact) =>
		artifact.user_id === $user?.id || $user?.role === 'admin';

	const selectArtifact = (id: string, shift = false) => {
		if (selectionBusy) return;
		const visible = groupNotes(artifacts ?? [])
			.flatMap(([, list]) => list)
			.filter((artifact) => canDelete(artifact))
			.map((artifact) => artifact.id);
		const index = visible.indexOf(id);
		if (index < 0) return;
		const next = new Set([...selectedArtifactIds].filter((id) => visible.includes(id)));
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
		selectedArtifactIds = next;
	};

	const clearSelection = () => {
		if (selectionBusy) return;
		selectedArtifactIds = new Set();
		selectionAnchor = null;
	};

	const deleteSelectedArtifacts = async (ids: string[]) => {
		if (selectionBusy || ids.length === 0) return;
		selectionBusy = true;
		const succeeded = new Set<string>();
		try {
			for (const id of ids) {
				const res = await deleteArtifactById(localStorage.token, id).catch((error) => {
					console.error(error);
					return null;
				});
				if (res) succeeded.add(id);
			}
			selectedArtifactIds = new Set([...selectedArtifactIds].filter((id) => !succeeded.has(id)));
			if (succeeded.size > 0) {
				toast.success($i18n.t('{{count}} artifacts deleted.', { count: succeeded.size }));
			}
			if (succeeded.size < ids.length) {
				toast.error(
					$i18n.t('{{count}} artifacts could not be deleted.', {
						count: ids.length - succeeded.size
					})
				);
			}
		} finally {
			selectionBusy = false;
		}
		await load();
	};

	onMount(() => {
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
			window.removeEventListener('focusin', onFocusIn);
			window.removeEventListener('keydown', onKeyDown);
			window.removeEventListener('keyup', onKeyUp);
			window.removeEventListener('blur', onBlur);
		};
	});

	onDestroy(() => clearTimeout(searchTimer));
</script>

<!-- LICENSE covers this Open WebUI browser-title identifier.
	Do not alter, remove, obscure, or replace it except as LICENSE permits:
	https://docs.openwebui.com/license. -->
<PageTitle title={$i18n.t('Artifacts') + ' / ' + $WEBUI_NAME} />

<svelte:window
	on:keydown={(event) => {
		if (
			event.key === 'Escape' &&
			!event.isComposing &&
			selectedArtifactIds.size > 0 &&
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

<ConfirmDialog
	bind:show={showDeleteSelectedConfirm}
	title={$i18n.t('Delete {{count}} artifacts?', { count: deleteSelectedIds.length })}
	confirmLabel={$i18n.t('Delete')}
	on:confirm={() => deleteSelectedArtifacts(deleteSelectedIds)}
/>

<ConfirmDialog
	bind:show={showDeleteConfirm}
	title={$i18n.t('Delete artifact?')}
	on:confirm={() => deleteTarget && remove(deleteTarget)}
>
	<div class="text-sm text-base-500 truncate">
		{$i18n.t('This will delete')} <span class="font-normal">{deleteTarget?.title}</span>.
	</div>
</ConfirmDialog>

<div class="space-y-0">
	<div class="flex h-8 w-full items-center gap-2 pb-1">
		<div class="sr-only" aria-live="polite" aria-atomic="true">
			{#if hasFilters && artifacts !== null}
				{total === 0
					? $i18n.t('No results found')
					: total === 1
						? $i18n.t('1 item')
						: $i18n.t('{{count}} items', { count: total })}
			{/if}
		</div>
		<label
			class="flex h-full min-w-0 flex-1 items-center gap-2 px-1 text-base-400 dark:text-base-500"
		>
			<Icon name="search" class="size-3.5 shrink-0" />
			<input
				bind:this={searchInput}
				class="min-w-0 flex-1 bg-transparent text-[0.8125rem] text-base-800 outline-hidden placeholder:text-base-400 dark:text-base-100 dark:placeholder:text-base-500"
				data-focus-fallback
				bind:value={query}
				on:input={onSearch}
				on:keydown={(event) => {
					if (event.key === 'Escape' && query) {
						query = '';
						onSearch();
					}
				}}
				aria-label={$i18n.t('Search artifacts')}
				placeholder={$i18n.t('Search artifacts')}
				maxlength="500"
			/>
			{#if query}
				<button
					type="button"
					class="flex size-4 shrink-0 items-center justify-center rounded-full hover:text-base-700 dark:hover:text-base-200"
					aria-label={$i18n.t('Clear search')}
					on:mousedown|preventDefault
					on:click={() => {
						query = '';
						onSearch();
						searchInput?.focus();
					}}
				>
					<XMark className="size-3" strokeWidth="2" />
				</button>
			{/if}
		</label>

		<div class="flex shrink-0 items-center gap-1">
			<FilterMenu bind:this={filterMenu} sections={filterSections} />
			<Dropdown align="end">
				<button
					type="button"
					class={iconButton}
					aria-label={$i18n.t('Display options')}
					title={$i18n.t('Display options')}
				>
					<AdjustmentsHorizontal className="size-3.75" />
				</button>
				<DropdownMenu slot="content" className="w-48">
					<div class={menuLabel}>{$i18n.t('Layout')}</div>
					{#each [[null, $i18n.t('List'), 'list'], ['grid', $i18n.t('Grid'), 'grid']] as const as [value, label, icon]}
						<button
							type="button"
							role="menuitemradio"
							aria-checked={displayOption === value}
							on:click={() => setDisplayOption(value)}
						>
							<Icon name={icon} class="size-3.5" />
							<span class="flex-1 text-start">{label}</span>
							{#if displayOption === value}<Check className="size-3! shrink-0" />{/if}
						</button>
					{/each}
				</DropdownMenu>
			</Dropdown>
		</div>
	</div>

	<FilterChips
		sections={filterSections}
		onOpen={() => filterMenu?.open()}
		onClear={() => filterMenu?.focus()}
	/>

	{#if artifacts === null}
		<div class="w-full h-full flex justify-center items-center my-16 mb-24">
			<Spinner className="size-5" />
		</div>
	{:else if artifacts.length === 0}
		<div class="flex min-h-[calc(100dvh-13rem)] w-full flex-col items-center justify-center">
			<div class="max-w-sm text-center text-base-900 dark:text-base-100">
				<div class="mb-1.5 text-sm">
					{hasFilters ? $i18n.t('No results found') : $i18n.t('No artifacts yet')}
				</div>
				<div class="text-center text-xs leading-5 text-base-500">
					{hasFilters
						? $i18n.t('Try adjusting your search or filter to find what you are looking for.')
						: $i18n.t(
								'Ask a model to build something you want to keep, such as a tracker, a dashboard or a game.'
							)}
				</div>
			</div>
		</div>
	{:else}
		<!-- Laid out like the note list: a quiet header, rows grouped by when they changed. -->
		<div class="@container h-full my-1">
			<div
				class="flex w-full items-center gap-2 px-2 pb-2 text-xs text-base-400 dark:text-base-600"
			>
				<div class="flex min-w-0 flex-1 items-center">
					<button
						class="flex min-w-0 items-center gap-1 py-0.5 text-start"
						type="button"
						on:click={() => setSortKey('name')}
					>
						{$i18n.t('Title')}
						{#if sortKey === 'name'}
							{#if sortDirection === 'asc'}
								<ChevronUp className="size-2" />
							{:else}
								<ChevronDown className="size-2" />
							{/if}
						{/if}
					</button>
				</div>
				<button
					class="flex shrink-0 items-center justify-end gap-1 py-0.5 text-end"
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
			</div>

			{#each groupNotes(artifacts) as [timeRange, group], idx (timeRange)}
				<div class="w-full px-2 pb-1 text-xs text-base-500 dark:text-base-500">
					{$i18n.t(timeRange)}
				</div>
				{#if displayOption === 'grid'}
					<!-- The note grid's tiles, with a picture of the page where a note shows its text. -->
					<div
						class="{idx < groupNotes(artifacts).length - 1
							? 'mb-3'
							: ''} grid grid-cols-[repeat(auto-fill,minmax(min(104px,100%),1fr))] gap-1.5 p-2"
					>
						{#each group as artifact (artifact.id)}
							<div
								class="group relative min-w-0 self-start rounded-xl {selectedArtifactIds.has(
									artifact.id
								)
									? 'bg-base-50/60 dark:bg-base-0/4'
									: ''} {shiftKey || selectedArtifactIds.size > 0 ? 'select-none' : ''}"
							>
								{#if selectedArtifactIds.size > 0}
									<button
										type="button"
										role="checkbox"
										aria-checked={selectedArtifactIds.has(artifact.id)}
										disabled={selectionBusy || !canDelete(artifact)}
										aria-label={$i18n.t('Select {{name}}', { name: artifact.title })}
										class="absolute top-3 right-[calc(50%_+_20px)] z-10 flex size-3.5 shrink-0 items-center justify-center rounded border disabled:opacity-40 {selectedArtifactIds.has(
											artifact.id
										)
											? 'border-base-900 bg-base-900 text-base-0 dark:border-base-200 dark:bg-base-200 dark:text-base-900'
											: 'border-base-300 bg-base-0 dark:border-base-600 dark:bg-base-850'}"
										on:click|stopPropagation={(event) =>
											selectArtifact(artifact.id, event.shiftKey)}
									>
										{#if selectedArtifactIds.has(artifact.id)}<Check
												className="size-2.5"
												strokeWidth="2"
											/>{/if}
									</button>
								{/if}
								<a
									href={`/artifacts/${artifact.id}`}
									on:mousedown={(event) => {
										if (event.shiftKey) event.preventDefault();
									}}
									on:click={(event) => {
										if (
											!event.metaKey &&
											!event.ctrlKey &&
											!event.altKey &&
											(event.shiftKey || selectedArtifactIds.size > 0)
										) {
											event.preventDefault();
											selectArtifact(artifact.id, event.shiftKey);
											return;
										}
										if (event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return;
										event.preventDefault();
										if (!selectionBusy) selectionAnchor = artifact.id;
										open(`/artifacts/${artifact.id}`);
									}}
									class="focus-ring flex min-w-0 flex-col items-center gap-1 rounded-xl px-1 pt-2 pb-1.5 text-center transition-colors duration-75 hover:bg-base-50/60 dark:hover:bg-base-0/4"
									aria-label={artifact.title}
								>
									<span
										class="flex h-[5.75rem] w-[4.75rem] shrink-0 items-center justify-center overflow-hidden rounded-lg border border-base-200 bg-base-0 text-base-400 shadow-xs dark:border-base-700 dark:bg-base-850 dark:text-base-500"
										aria-hidden="true"
									>
										{#if getArtifactPreviewUrl(artifact)}
											<img
												src={getArtifactPreviewUrl(artifact)}
												alt=""
												loading="lazy"
												class="size-full object-cover object-top"
											/>
										{:else}
											<ArtifactIcon className="size-5" strokeWidth="1.2" />
										{/if}
									</span>
									<Tooltip content={artifact.title} className="w-full min-w-0" placement="top">
										<span
											dir="auto"
											class="block w-full min-w-0 truncate text-[0.8125rem] leading-[18px] text-base-800 dark:text-base-200"
											>{artifact.title}</span
										>
									</Tooltip>
									<span
										class="block w-full min-w-0 truncate text-xs leading-4 text-base-500 dark:text-base-400"
									>
										{dayjs(artifact.updated_at / 1000000)
											.locale($i18n.language)
											.fromNow()}
									</span>
								</a>
								{#if shiftKey && selectedArtifactIds.size === 0 && canDelete(artifact)}
									<Tooltip content={$i18n.t('Delete')}>
										<button
											class="absolute top-2.5 left-[calc(50%_+_12px)] flex size-6 items-center justify-center rounded-md bg-base-0/90 text-base-500 shadow-xs backdrop-blur-sm transition hover:text-base-800 dark:bg-base-800/90 dark:text-base-400 dark:hover:text-base-100"
											type="button"
											aria-label={$i18n.t('Delete')}
											on:click={(e) => {
												e.preventDefault();
												e.stopPropagation();
												remove(artifact);
											}}
										>
											<GarbageBin className="size-3.5" />
										</button>
									</Tooltip>
								{/if}
							</div>
						{/each}
					</div>
				{:else}
					<ul
						class="{idx < groupNotes(artifacts).length - 1 ? 'mb-3' : ''} flex flex-col gap-y-0.5"
						aria-label={$i18n.t(timeRange)}
					>
						{#each group as artifact (artifact.id)}
							<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_noninteractive_element_interactions -->
							<li
								data-artifact-item
								class="group flex min-h-8 w-full cursor-pointer items-center gap-2 rounded-xl px-2 py-[0.375rem] text-start transition hover:bg-base-50 focus-within:bg-base-50 dark:hover:bg-base-900 dark:focus-within:bg-base-900 {selectedArtifactIds.has(
									artifact.id
								)
									? 'bg-base-50 dark:bg-base-900'
									: ''} {shiftKey || selectedArtifactIds.size > 0 ? 'select-none' : ''}"
								on:mousedown={(e) => {
									if (e.shiftKey) e.preventDefault();
								}}
								on:click={(e) => {
									if (e.target instanceof Element && e.target.closest('button, [role="menu"]'))
										return;
									if (!e.metaKey && !e.ctrlKey && !e.altKey) {
										if (e.shiftKey || selectedArtifactIds.size > 0) {
											selectArtifact(artifact.id, e.shiftKey);
											return;
										}
										if (!selectionBusy) selectionAnchor = artifact.id;
									}
									if (e.target instanceof Element && e.target.closest('a')) return;
									open(`/artifacts/${artifact.id}`);
								}}
							>
								{#if selectedArtifactIds.size > 0}
									<button
										type="button"
										role="checkbox"
										aria-checked={selectedArtifactIds.has(artifact.id)}
										disabled={selectionBusy || !canDelete(artifact)}
										aria-label={$i18n.t('Select {{name}}', { name: artifact.title })}
										class="flex size-3.5 shrink-0 items-center justify-center rounded border disabled:opacity-40 {selectedArtifactIds.has(
											artifact.id
										)
											? 'border-base-900 bg-base-900 text-base-0 dark:border-base-200 dark:bg-base-200 dark:text-base-900'
											: 'border-base-300 dark:border-base-600'}"
										on:click|stopPropagation={(event) =>
											selectArtifact(artifact.id, event.shiftKey)}
									>
										{#if selectedArtifactIds.has(artifact.id)}<Check
												className="size-2.5"
												strokeWidth="2"
											/>{/if}
									</button>
								{/if}
								<div class="flex min-w-0 flex-1 items-center gap-2">
									<Tooltip content={artifact.title} className="min-w-0" placement="top-start">
										<a
											href={`/artifacts/${artifact.id}`}
											dir="auto"
											class="focus-ring block h-[1.25rem] truncate rounded text-[0.8125rem] leading-5 text-base-800 group-hover:underline focus-visible:underline dark:text-base-200"
											on:click|preventDefault={(e) => {
												if (
													!e.metaKey &&
													!e.ctrlKey &&
													!e.altKey &&
													(e.shiftKey || selectedArtifactIds.size > 0)
												)
													return;
												open(`/artifacts/${artifact.id}`);
											}}>{artifact.title}</a
										>
									</Tooltip>
								</div>

								<div class="ms-2 flex shrink-0 items-center justify-end gap-3">
									<div
										class="hidden max-w-44 shrink-0 truncate text-end text-[0.6875rem] leading-5 text-base-500 dark:text-base-500 md:block {shiftKey ||
										selectedArtifactIds.size > 0
											? 'pointer-events-none'
											: ''}"
									>
										<span class="flex min-w-0 max-w-44 items-center gap-1.75">
											<ProfileImage
												src={artifact.user?.id
													? `/api/v1/users/${artifact.user.id}/profile/image`
													: '/user.png'}
												className="size-4 shrink-0 rounded-full!"
											/>
											<span class="min-w-0 max-w-24 truncate">
												{capitalizeFirstLetter(artifact.user?.name ?? $i18n.t('Deleted User'))}
											</span>
										</span>
									</div>

									<!-- The menu takes the date's place on hover, so nothing shifts. -->
									<div
										class="date-slot relative flex w-14 shrink-0 items-center justify-end"
										class:open={shiftKey && selectedArtifactIds.size === 0 && canDelete(artifact)}
									>
										<Tooltip
											as="span"
											className="row-date flex shrink-0"
											placement="top-end"
											content={formatDateDetails(artifact.updated_at / 1000000000, $i18n.language)}
										>
											<time
												class="w-14 text-end text-[0.6875rem] whitespace-nowrap tabular-nums text-base-400 dark:text-base-500"
												datetime={dayjs(artifact.updated_at / 1000000).toISOString()}
												>{formatShortDate(artifact.updated_at / 1000000000, $i18n.language)}</time
											>
										</Tooltip>
										{#if shiftKey && selectedArtifactIds.size === 0 && canDelete(artifact)}
											<div class="row-menu absolute inset-y-0 end-0 flex items-center">
												<Tooltip content={$i18n.t('Delete')}>
													<button
														class="flex size-5 shrink-0 items-center justify-center rounded-lg text-base-400 transition hover:text-base-700 dark:text-base-500 dark:hover:text-base-200"
														type="button"
														aria-label={$i18n.t('Delete')}
														on:click={(e) => {
															e.preventDefault();
															e.stopPropagation();
															remove(artifact);
														}}
													>
														<GarbageBin className="size-3.5" />
													</button>
												</Tooltip>
											</div>
										{:else if canDelete(artifact)}
											<div class="row-menu absolute inset-y-0 end-0 flex items-center">
												<Dropdown align="end" closeOnSelect>
													<button
														class="flex size-5 shrink-0 items-center justify-center rounded-lg text-base-400 transition hover:text-base-700 dark:text-base-500 dark:hover:text-base-200"
														type="button"
														aria-label={$i18n.t('More')}
													>
														<EllipsisHorizontal className="size-3.5" />
													</button>
													<DropdownMenu slot="content" className="w-40">
														<button
															type="button"
															on:click={() => {
																deleteTarget = artifact;
																showDeleteConfirm = true;
															}}
														>
															<GarbageBin className="size-3.5" />
															<span class="flex-1 text-start">{$i18n.t('Delete')}</span>
														</button>
													</DropdownMenu>
												</Dropdown>
											</div>
										{/if}
									</div>
								</div>
							</li>
						{/each}
					</ul>
				{/if}
			{/each}

			{#if selectedArtifactIds.size > 0}
				<div
					class="sticky bottom-0 z-10 flex items-center justify-between gap-1 bg-base-0 px-2 py-1 text-[0.6875rem] text-base-500 dark:bg-base-900 dark:text-base-400"
					aria-busy={selectionBusy}
				>
					<span role="status"
						>{$i18n.t('{{count}} selected', { count: selectedArtifactIds.size })}</span
					>
					<div class="flex items-center gap-0.5">
						<Tooltip content={$i18n.t('Delete')}>
							<button
								type="button"
								aria-label={$i18n.t('Delete')}
								disabled={selectionBusy}
								class="flex size-6 items-center justify-center rounded-md hover:bg-base-100 hover:text-base-900 dark:hover:bg-base-850 dark:hover:text-base-100 disabled:opacity-40"
								on:click={() => {
									deleteSelectedIds = [...selectedArtifactIds];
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
		</div>

		{#if total > PER_PAGE}
			<div class="flex justify-center mt-4 mb-2">
				<Pagination bind:page count={total} perPage={PER_PAGE} />
			</div>
		{/if}
	{/if}
</div>

<style>
	/* As in the note list: the menu replaces the date on hover or focus; touch shows the menu. */
	.date-slot.open .row-menu {
		opacity: 1;
		pointer-events: auto;
	}
	.date-slot.open :global(.row-date) {
		opacity: 0;
	}
	@media (hover: hover) {
		.date-slot:not(.open) .row-menu {
			opacity: 0;
			pointer-events: none;
		}
		:global([data-artifact-item]:hover) .date-slot .row-menu,
		:global([data-artifact-item]:focus-within) .date-slot .row-menu {
			opacity: 1;
			pointer-events: auto;
		}
		:global([data-artifact-item]:hover) .date-slot :global(.row-date),
		:global([data-artifact-item]:focus-within) .date-slot :global(.row-date) {
			opacity: 0;
		}
	}
</style>
