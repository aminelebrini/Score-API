<template>
	<main class="relative min-h-screen overflow-hidden bg-slate-950 text-white">
		<div class="pointer-events-none absolute inset-0">
			<div class="absolute -left-24 top-0 h-72 w-72 rounded-full bg-emerald-500/20 blur-3xl"></div>
			<div class="absolute right-0 top-20 h-96 w-96 rounded-full bg-cyan-500/10 blur-3xl"></div>
			<div class="absolute bottom-0 left-1/2 h-80 w-80 -translate-x-1/2 rounded-full bg-fuchsia-500/10 blur-3xl"></div>
		</div>

		<div class="relative mx-auto max-w-6xl px-4 py-10 sm:px-6 lg:px-8 lg:py-14">
            <Header />
			<select v-model="selectedate" @change="fetchMatches(selectedate)">
				<option value="">Select a date</option>
				<option :value="formatDate(new Date(Date.now() - 86400000))">
					{{ formatDate(new Date(Date.now() - 86400000)) }}
				</option>
				<option :value="formatDate(new Date())">{{ formatDate(new Date()) }}</option>
                <option :value="formatDate(new Date(Date.now() + 86400000))">
                    {{ formatDate(new Date(Date.now() + 86400000)) }}
                </option>
			</select>
			<section class="mt-8 grid gap-5 lg:grid-cols-2 xl:grid-cols-3" aria-label="Liste des matchs de football">
				<article v-for="matche in matches" :key="matche.id" class="group rounded-3xl border border-white/10 bg-slate-900/70 p-5 shadow-xl shadow-black/20 transition duration-300 hover:-translate-y-1 hover:border-emerald-400/40 hover:bg-slate-900/90">
					<div class="flex items-center justify-between gap-4">
						<span class="rounded-full bg-emerald-400/10 px-3 py-1 text-xs font-semibold uppercase tracking-[0.22em] text-emerald-300">{{ matche.tournament?.uniqueTournament?.name ?? matche.tournament?.name ?? 'Tournoi' }}</span>
						<span class="rounded-full border border-emerald-400/30 bg-emerald-400/10 px-3 py-1 text-xs font-semibold text-emerald-300">En direct</span>
					</div>

					<div class="mt-6 grid grid-cols-[1fr_auto_1fr] items-center gap-4">
						<div>
							<p class="text-lg font-bold text-white">{{ matche.homeTeam.name }}</p>
							<p class="mt-1 text-sm text-slate-400">Domicile</p>
						</div>
						<div class="rounded-2xl bg-white/5 px-4 py-3 text-center">
							<p class="text-2xl font-black text-white">{{ matche.homeScore?.current ?? '-' }} - {{ matche.awayScore?.current ?? '-' }}</p>
						</div>
						<div class="text-right">
							<p class="text-lg font-bold text-white">{{ matche.awayTeam.name }}</p>
							<p class="mt-1 text-sm text-slate-400">Extérieur</p>
						</div>
					</div>

					<div class="mt-6 flex items-center justify-between border-t border-white/10 pt-4 text-sm text-slate-400">
						<span>Parc des Princes</span>
						<span>72e minute</span>
					</div>
				</article>
			</section>
		</div>
	</main>
</template>
<script lang="ts">
import { defineComponent } from 'vue';

type Match = {
    id: number;
    homeTeam: { name: string };
    awayTeam: { name: string };
	tournament?: {
		name?: string;
		uniqueTournament?: {
			name?: string;
		};
	};
	homeScore?: { current?: number };
	awayScore?: { current?: number };
};
export default defineComponent({
    name: 'Home',
    data(){
		const now = new Date();
		const today = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`;
        return {
			selectedate: today,
            matches: [] as Match[],
        }
    },
	mounted() {
		this.fetchMatches(this.selectedate);
	},
    methods: {
        async fetchMatches(date: string) {
			if (!date) {
				this.matches = [];
				return;
			}

			try {
				const response = await fetch('https://www.sofascore.com/api/v1/unique-tournament/23/scheduled-events/' + date);
				const data = await response.json();
				this.matches = Array.isArray(data?.events) ? data.events : [];
			} catch {
				this.matches = [];
			}
        },
        formatDate(date: Date): string {
            const year = date.getFullYear();
            const month = String(date.getMonth() + 1).padStart(2, '0');
            const day = String(date.getDate()).padStart(2, '0');
            return `${year}-${month}-${day}`;
        }
        
    }
});

</script>
