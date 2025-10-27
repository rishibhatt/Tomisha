<script lang="ts">
    import handshake from '$lib/assets/handshake.svg';

</script>

<section class="relative overflow-hidden borders">
	<div 
		class="absolute inset-0 w-full h-full"
		style="top: 13px; left: -880.22900390625px; width: 3135px; height: 659px; background: transparent linear-gradient(102deg, #EBF4FF 0%, #E6FFFA 100%) 0% 0% no-repeat padding-box; opacity: 1;"
	></div>
	
	<div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 lg:py-24">
		<div class="flex flex-col lg:hidden gap-8 items-center">

			<h1 class="text-4xl md:text-5xl font-bold text-gray-800 leading-tight text-center">
				Deine Job<br>
				<span class="text-gray-700">website</span>
			</h1>

			<div class="flex justify-center">
				<div class="relative w-80 h-80">
					<div class="absolute inset-0 bg-white rounded-full shadow-2xl flex items-center justify-center">
						<img alt="landing-image" src={handshake} class="w-[90%] h-[90%]" />
					</div>
				</div>
			</div>
			
			<button class="w-full max-w-sm bg-gradient-to-r from-teal-500 to-blue-600 hover:from-teal-600 hover:to-blue-700 text-white px-8 py-4 rounded-lg text-lg font-semibold transition-all duration-300 transform hover:scale-105 shadow-lg">
				Kostenlos Registrieren
			</button>
		</div>

		<div class="hidden lg:grid grid-cols-2 gap-12 items-center">
			

			<div class="text-left">
				<h1 class="text-5xl lg:text-6xl font-bold text-gray-800 mb-8 leading-tight">
					Deine Job<br>
					<span class="text-gray-700">website</span>
				</h1>

				<button class="bg-gradient-to-r from-teal-500 to-blue-600 hover:from-teal-600 hover:to-blue-700 text-white px-8 py-4 rounded-lg text-lg font-semibold transition-all duration-300 transform hover:scale-105 shadow-lg">
					Kostenlos Registrieren
				</button>
			</div>
			
			<!-- Right Side - Illustration -->
			<div class="flex justify-end">
				<div class="relative w-96 h-96">
					<!-- Handshake Illustration -->
					<div class="absolute inset-0 bg-white rounded-full shadow-2xl flex items-center justify-center">
						<img alt="landing-image" src={handshake} class="w-[90%] h-[90%]" />
					</div>
				</div>
			</div>
		</div>
	</div>
</section>
