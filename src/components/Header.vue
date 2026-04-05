<template>
	<header class="relative z-10 border-b border-white/10 bg-slate-950/80 backdrop-blur-xl">
		<div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
			<RouterLink to="/" class="group flex items-center gap-3">
				<div class="flex h-11 w-11 items-center justify-center rounded-2xl bg-gradient-to-br from-emerald-400 via-cyan-400 to-fuchsia-500 shadow-lg shadow-emerald-500/20 transition duration-300 group-hover:scale-105">
					<span class="text-lg font-black text-slate-950">S</span>
				</div>
				<div>
					<p class="text-sm font-semibold uppercase tracking-[0.28em] text-emerald-300">Score API</p>
					<p class="text-xs text-slate-400">Football live dashboard</p>
				</div>
			</RouterLink>

			<nav class="hidden items-center gap-2 md:flex">
				<RouterLink
					to="/"
					class="rounded-full border border-white/10 bg-white/5 px-4 py-2 text-sm font-medium text-slate-200 transition duration-300 hover:border-emerald-400/40 hover:bg-emerald-400/10 hover:text-white"
				>
					Matchs
				</RouterLink>
				<a
					href="#"
					class="rounded-full border border-white/10 px-4 py-2 text-sm font-medium text-slate-400 transition duration-300 hover:border-white/20 hover:bg-white/5 hover:text-white"
				>
					Classement
				</a>
			</nav>

			<div class="flex items-center gap-3">
				<div class="hidden rounded-full border border-emerald-400/20 bg-emerald-400/10 px-3 py-1 text-xs font-semibold uppercase tracking-[0.2em] text-emerald-300 sm:block">
					Live
				</div>
				<div class="h-10 w-10 rounded-full border border-white/10 bg-slate-900/80 ring-1 ring-white/5"></div>
			</div>
		</div>
	</header>
</template>
