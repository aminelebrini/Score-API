<template>
	<main class="relative min-h-screen overflow-hidden bg-slate-950 text-white">
		<div class="pointer-events-none absolute inset-0">
			<div class="absolute -left-24 top-0 h-80 w-80 rounded-full bg-emerald-500/20 blur-3xl"></div>
			<div class="absolute right-0 top-12 h-96 w-96 rounded-full bg-cyan-500/10 blur-3xl"></div>
			<div class="absolute bottom-0 left-1/2 h-96 w-96 -translate-x-1/2 rounded-full bg-amber-400/10 blur-3xl"></div>
		</div>

		<section class="relative mx-auto max-w-6xl px-4 pb-16 pt-12 sm:px-6 lg:px-8 lg:pt-16">
			<div class="grid gap-8 lg:grid-cols-[1.1fr_0.9fr] lg:items-center">
				<div>
					<p class="inline-flex rounded-full border border-emerald-400/30 bg-emerald-400/10 px-3 py-1 text-xs font-semibold uppercase tracking-[0.22em] text-emerald-300">
						Bienvenue
					</p>
					<h1 class="mt-5 text-4xl font-black leading-tight sm:text-5xl lg:text-6xl">
						Toute l'actualite du foot
						<span class="block text-cyan-300">en direct et en clair</span>
					</h1>
					<p class="mt-5 max-w-xl text-sm leading-7 text-slate-300 sm:text-base">
						Score API centralise scores live, calendrier et competitions dans une
						interface simple, rapide et faite pour les passionnes.
					</p>

					<div class="mt-8 flex flex-wrap items-center gap-3">
						<a href="#live" class="rounded-full bg-emerald-400 px-5 py-2.5 text-sm font-bold text-slate-950 transition hover:bg-emerald-300">
							Voir les matchs
						</a>
						<a href="#competitions" class="rounded-full border border-white/20 px-5 py-2.5 text-sm font-semibold text-white transition hover:border-cyan-300 hover:text-cyan-200">
							Explorer les competitions
						</a>
					</div>
				</div>

				<div class="rounded-3xl border border-white/10 bg-white/5 p-6 backdrop-blur-xl">
					<p class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-300">Apercu aujourd'hui</p>
					<div class="mt-4 grid grid-cols-3 gap-3">
						<div class="rounded-2xl border border-white/10 bg-slate-900/70 p-3 text-center">
							<p class="text-2xl font-black text-emerald-300">18</p>
							<p class="text-[11px] uppercase tracking-[0.18em] text-slate-400">Live</p>
						</div>
						<div class="rounded-2xl border border-white/10 bg-slate-900/70 p-3 text-center">
							<p class="text-2xl font-black text-cyan-300">42</p>
							<p class="text-[11px] uppercase tracking-[0.18em] text-slate-400">Programmes</p>
						</div>
						<div class="rounded-2xl border border-white/10 bg-slate-900/70 p-3 text-center">
							<p class="text-2xl font-black text-amber-300">11</p>
							<p class="text-[11px] uppercase tracking-[0.18em] text-slate-400">Termines</p>
						</div>
					</div>

					<div class="mt-5 space-y-2 text-sm text-slate-300">
						<p>Top choc: Manchester City vs Liverpool</p>
						<p>Prochain coup d'envoi: 20:45</p>
					</div>
				</div>
			</div>

			<section id="competitions" class="mt-14">
				<h2 class="text-2xl font-bold">Competitions phares</h2>
				<div class="mt-5 grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
					<div class="rounded-2xl border border-white/10 bg-slate-900/70 p-4">
						<p class="text-sm text-slate-400">France</p>
						<p class="mt-1 font-semibold">Ligue 1</p>
					</div>
					<div class="rounded-2xl border border-white/10 bg-slate-900/70 p-4">
						<p class="text-sm text-slate-400">Angleterre</p>
						<p class="mt-1 font-semibold">Premier League</p>
					</div>
					<div class="rounded-2xl border border-white/10 bg-slate-900/70 p-4">
						<p class="text-sm text-slate-400">Italie</p>
						<p class="mt-1 font-semibold">Serie A</p>
					</div>
					<div class="rounded-2xl border border-white/10 bg-slate-900/70 p-4">
						<p class="text-sm text-slate-400">Espagne</p>
						<p class="mt-1 font-semibold">LaLiga</p>
					</div>
				</div>
			</section>

			<section id="live" class="mt-14 rounded-3xl border border-white/10 bg-gradient-to-r from-emerald-500/15 via-cyan-500/10 to-amber-400/15 p-6">
				<h3 class="text-xl font-bold">Pret a suivre les matchs ?</h3>
				<p class="mt-2 text-sm text-slate-200">
					Choisis une date et commence a suivre les rencontres en direct.
				</p>
			</section>
		</section>
	</main>
</template>
