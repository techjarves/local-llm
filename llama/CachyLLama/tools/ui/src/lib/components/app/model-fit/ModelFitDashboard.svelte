<script lang="ts">
	import { onMount } from 'svelte';
	import { Cpu, RefreshCw, Search } from '@lucide/svelte';
	import { Button } from '$lib/components/ui/button';
	import { buildProxiedUrl } from '$lib/utils';

	type LlmfitSystem = {
		node?: { name?: string; os?: string };
		system?: {
			available_ram_gb?: number;
			backend?: string;
			cpu_cores?: number;
			cpu_name?: string;
			gpu_name?: string;
			gpu_vram_gb?: number;
			total_ram_gb?: number;
			unified_memory?: boolean;
		};
	};

	type LlmfitModel = {
		name: string;
		provider?: string;
		parameter_count?: string;
		fit_label?: string;
		fit_level?: string;
		run_mode_label?: string;
		runtime_label?: string;
		score?: number;
		estimated_tps?: number;
		utilization_pct?: number;
		context_length?: number;
		release_date?: string | null;
		memory_required_gb?: number;
		best_quant?: string;
		use_case?: string;
	};

	type LlmfitModelsResponse = LlmfitSystem & {
		total_models?: number;
		returned_models?: number;
		models?: LlmfitModel[];
	};

	let loading = $state(true);
	let error = $state('');
	let systemData = $state<LlmfitSystem>({});
	let models = $state<LlmfitModel[]>([]);
	let totalModels = $state(0);
	let returnedModels = $state(0);
	let search = $state('');
	let minFit = $state('marginal');
	let runtime = $state('any');
	let sort = $state('score');
	let limit = $state('50');

	const API_BASE = 'http://127.0.0.1:8787/api/v1';

	function fmt(value: number | undefined, digits = 1) {
		return typeof value === 'number' && Number.isFinite(value) ? value.toFixed(digits) : '-';
	}

	function fmtInt(value: number | undefined) {
		return typeof value === 'number' && Number.isFinite(value) ? value.toLocaleString() : '-';
	}

	function fitClass(level: string | undefined) {
		if (level === 'perfect') return 'text-emerald-400';
		if (level === 'good') return 'text-sky-400';
		if (level === 'marginal') return 'text-amber-400';
		return 'text-destructive';
	}

	function runModeClass(mode: string | undefined) {
		return mode?.toLowerCase().includes('gpu') ? 'text-emerald-400' : 'text-amber-400';
	}

	async function getJson<T>(path: string): Promise<T> {
		const response = await fetch(buildProxiedUrl(`${API_BASE}${path}`), {
			headers: { Accept: 'application/json' }
		});

		if (!response.ok) {
			throw new Error(`llmfit API returned HTTP ${response.status}`);
		}

		return response.json();
	}

	async function loadData() {
		loading = true;
		error = '';

		try {
			const params = new URLSearchParams({
				limit,
				min_fit: minFit,
				sort
			});

			if (search.trim()) params.set('search', search.trim());
			if (runtime !== 'any') params.set('runtime', runtime);

			const [system, modelResponse] = await Promise.all([
				getJson<LlmfitSystem>('/system'),
				getJson<LlmfitModelsResponse>(`/models?${params}`)
			]);

			systemData = system;
			models = modelResponse.models ?? [];
			totalModels = modelResponse.total_models ?? models.length;
			returnedModels = modelResponse.returned_models ?? models.length;
		} catch (err) {
			error = err instanceof Error ? err.message : 'Unable to load llmfit data';
		} finally {
			loading = false;
		}
	}

	onMount(() => {
		void loadData();
	});
</script>

<section class="flex h-dvh min-h-0 w-full flex-col bg-background text-foreground">
	<header
		class="flex shrink-0 items-center justify-between gap-3 border-b border-border/40 py-3 pr-4 pl-16 md:px-6"
	>
		<div class="flex min-w-0 items-center gap-2">
			<Cpu class="h-5 w-5 shrink-0" />
			<h1 class="truncate text-lg font-semibold">Model Fit</h1>
		</div>

		<Button variant="outline" size="sm" onclick={loadData} disabled={loading}>
			<RefreshCw class="h-3.5 w-3.5" />
			Refresh
		</Button>
	</header>

	<div class="min-h-0 flex-1 overflow-auto p-3 md:p-5">
		{#if error}
			<div class="rounded-lg border border-destructive/30 bg-destructive/10 p-4 text-sm text-destructive">
				{error}
			</div>
		{/if}

		<div class="grid gap-4">
			<section class="rounded-lg border border-border bg-card p-4">
				<div class="mb-4 flex flex-col justify-between gap-3 md:flex-row md:items-center">
					<div>
						<p class="text-xs uppercase tracking-[0.12em] text-muted-foreground">
							{systemData.node?.name ?? 'unknown-node'} · {systemData.node?.os ?? 'local'}
						</p>
						<h2 class="mt-1 text-lg font-semibold">System Summary</h2>
					</div>
					<div class="text-sm text-muted-foreground">{systemData.system?.backend ?? 'Local'}</div>
				</div>

				<div class="grid gap-3 md:grid-cols-2 xl:grid-cols-4">
					<div class="rounded-md border border-border bg-background p-3">
						<p class="text-xs uppercase text-muted-foreground">CPU</p>
						<p class="mt-2 font-semibold">{systemData.system?.cpu_name ?? '-'}</p>
						<p class="text-sm text-muted-foreground">{systemData.system?.cpu_cores ?? '-'} cores</p>
					</div>
					<div class="rounded-md border border-border bg-background p-3">
						<p class="text-xs uppercase text-muted-foreground">Total RAM</p>
						<p class="mt-2 font-semibold">{fmt(systemData.system?.total_ram_gb)} GB</p>
					</div>
					<div class="rounded-md border border-border bg-background p-3">
						<p class="text-xs uppercase text-muted-foreground">Available RAM</p>
						<p class="mt-2 font-semibold">{fmt(systemData.system?.available_ram_gb)} GB</p>
					</div>
					<div class="rounded-md border border-border bg-background p-3">
						<p class="text-xs uppercase text-muted-foreground">GPU</p>
						<p class="mt-2 font-semibold">
							{systemData.system?.gpu_name ?? '-'} ({fmt(systemData.system?.gpu_vram_gb)} GB)
						</p>
						<p class="text-sm text-muted-foreground">
							{systemData.system?.unified_memory ? 'Unified memory' : 'Dedicated memory'}
						</p>
					</div>
				</div>
			</section>

			<section class="rounded-lg border border-border bg-card p-4">
				<div class="mb-4 flex flex-col justify-between gap-3 lg:flex-row lg:items-center">
					<div>
						<h2 class="text-lg font-semibold">Model Fit Explorer</h2>
						<p class="text-sm text-muted-foreground">
							{returnedModels} shown / {totalModels} matched
						</p>
					</div>
					<div class="grid gap-2 md:grid-cols-5">
						<label class="relative md:col-span-2">
							<Search class="pointer-events-none absolute top-2.5 left-3 h-4 w-4 text-muted-foreground" />
							<input
								class="h-9 w-full rounded-md border border-input bg-background pr-3 pl-9 text-sm outline-none focus:ring-2 focus:ring-ring"
								placeholder="Search models"
								bind:value={search}
								onkeydown={(event) => event.key === 'Enter' && loadData()}
							/>
						</label>
						<select
							class="h-9 rounded-md border border-input bg-background px-3 text-sm"
							bind:value={minFit}
							onchange={loadData}
						>
							<option value="marginal">Runnable</option>
							<option value="good">Good+</option>
							<option value="perfect">Perfect</option>
						</select>
						<select
							class="h-9 rounded-md border border-input bg-background px-3 text-sm"
							bind:value={runtime}
							onchange={loadData}
						>
							<option value="any">Any runtime</option>
							<option value="mlx">MLX</option>
							<option value="llamacpp">llama.cpp</option>
							<option value="vllm">vLLM</option>
						</select>
						<select
							class="h-9 rounded-md border border-input bg-background px-3 text-sm"
							bind:value={sort}
							onchange={loadData}
						>
							<option value="score">Score</option>
							<option value="tps">TPS</option>
							<option value="params">Params</option>
							<option value="mem">Memory</option>
							<option value="ctx">Context</option>
							<option value="date">Release</option>
						</select>
					</div>
				</div>

				<div class="overflow-auto rounded-md border border-border">
					<table class="w-full min-w-[980px] text-sm">
						<thead class="bg-muted/50 text-xs uppercase text-muted-foreground">
							<tr>
								<th class="px-3 py-2 text-left font-medium">Model</th>
								<th class="px-3 py-2 text-left font-medium">Provider</th>
								<th class="px-3 py-2 text-left font-medium">Params</th>
								<th class="px-3 py-2 text-left font-medium">Fit</th>
								<th class="px-3 py-2 text-left font-medium">Mode</th>
								<th class="px-3 py-2 text-left font-medium">Runtime</th>
								<th class="px-3 py-2 text-right font-medium">Score</th>
								<th class="px-3 py-2 text-right font-medium">TPS</th>
								<th class="px-3 py-2 text-right font-medium">Mem%</th>
								<th class="px-3 py-2 text-right font-medium">Context</th>
							</tr>
						</thead>
						<tbody>
							{#if loading}
								<tr>
									<td class="px-3 py-8 text-center text-muted-foreground" colspan="10">Loading...</td>
								</tr>
							{:else if models.length === 0}
								<tr>
									<td class="px-3 py-8 text-center text-muted-foreground" colspan="10">No models found</td>
								</tr>
							{:else}
								{#each models as model (model.name)}
									<tr class="border-t border-border hover:bg-muted/40">
										<td class="max-w-[26rem] truncate px-3 py-2 font-medium" title={model.name}>
											{model.name}
										</td>
										<td class="px-3 py-2 text-muted-foreground">{model.provider ?? '-'}</td>
										<td class="px-3 py-2">{model.parameter_count ?? '-'}</td>
										<td class="px-3 py-2 font-medium {fitClass(model.fit_level)}">
											{model.fit_label ?? '-'}
										</td>
										<td class="px-3 py-2 font-medium {runModeClass(model.run_mode_label)}">
											{model.run_mode_label ?? '-'}
										</td>
										<td class="px-3 py-2">{model.runtime_label ?? '-'}</td>
										<td class="px-3 py-2 text-right">{fmt(model.score)}</td>
										<td class="px-3 py-2 text-right">{fmt(model.estimated_tps)}</td>
										<td class="px-3 py-2 text-right">{fmt(model.utilization_pct)}</td>
										<td class="px-3 py-2 text-right">{fmtInt(model.context_length)}</td>
									</tr>
								{/each}
							{/if}
						</tbody>
					</table>
				</div>
			</section>
		</div>
	</div>
</section>
