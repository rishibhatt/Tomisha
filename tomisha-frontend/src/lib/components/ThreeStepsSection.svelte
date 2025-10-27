<script lang="ts">
	import step1 from '$lib/assets/step-1.svg';
	import step2 from '$lib/assets/step-2.svg';
	import step3 from '$lib/assets/step-3.svg';
	import step1Arbeitgeber from '$lib/assets/step-1.svg';
	import step2Arbeitgeber from '$lib/assets/step2Arbeitgeber.svg';
	import step3Arbeitgeber from '$lib/assets/step3Arbeitgeber.svg';
	import step1Temporärbüro from '$lib/assets/step-1.svg';
	import step2Temporärbüro from '$lib/assets/step2Tempo.svg';
	import step3Temporärbüro from '$lib/assets/step3Tempo.svg';
	
	import leftArrow from '$lib/assets/left-arrow.svg';
	import rightArrow from '$lib/assets/right-arrow.svg';

	let activeTab = $state<'Arbeitnehmer' | 'Arbeitgeber' | 'Temporärbüro'>('Arbeitnehmer');

	const tabData: Record<'Arbeitnehmer' | 'Arbeitgeber' | 'Temporärbüro', {
		title: string;
		step1: { number: string; title: string; image: string; description: string };
		step2: { number: string; title: string; image: string; description: string };
		step3: { number: string; title: string; image: string; description: string };
	}> = {
		'Arbeitnehmer': {
			title: 'Drei einfache Schritte zu deinem neuen Job',
			step1: {
				number: '1.',
				title: 'Erstellen dein Lebenslauf',
				image: step1,
				description: 'Erstelle dein professionelles Profil und Lebenslauf'
			},
			step2: {
				number: '2.',
				title: 'Erhalte Jobangebote',
				image: step2,
				description: 'Erhalte passende Jobangebote von Unternehmen'
			},
			step3: {
				number: '3.',
				title: 'Mit nur einem Klick bewerben',
				image: step3,
				description: 'Bewirb dich mit nur einem Klick auf passende Stellen'
			}
		},
		'Arbeitgeber': {
			title: 'Drei einfache Schritte zu deinem neuen Mitarbeiter',
			step1: {
				number: '1.',
				title: 'Erstellen dein Unternehmensprofil',
				image: step1Arbeitgeber,
				description: 'Erstelle dein Unternehmensprofil und beschreibe deine Anforderungen'
			},
			step2: {
				number: '2.',
				title: 'Erstellen ein Jobinserat',
				image: step2Arbeitgeber,
				description: 'Erstelle ein Jobinserat und beschreibe deine Anforderungen'
			},
			step3: {
				number: '3.',
				title: 'Wähle deinen neuen Mitarbeiter aus',
				image: step3Arbeitgeber,
				description: 'Wähle deinen neuen Mitarbeiter aus'
			}
		},
		'Temporärbüro': {
			title: 'Drei einfache Schritte zur Vermittlung neuer Mitarbeiter',
			step1: {
				number: '1.',
				title: 'Erstellen dein Unternehmensprofil',
				image: step1Temporärbüro,
				description: 'Erstelle dein Unternehmensprofil und beschreibe deine Anforderungen'
			},
			step2: {
				number: '2.',
				title: 'Erhalte Vermittlungs-angebot von Arbeitgeber',
				image: step2Temporärbüro,
				description: 'Erhalte passende Vermittlungsangebote von Arbeitgebern'
			},
			step3: {
				number: '3.',
				title: 'Vermittlung nach Provision oder Stundenlohn',
				image: step3Temporärbüro,
				description: 'Vermittlung erfolgt nach Provision oder Stundenlohn'
			}
		}
	};

	function setActiveTab(tab: 'Arbeitnehmer' | 'Arbeitgeber' | 'Temporärbüro') {
		activeTab = tab;
	}
</script>

<section class="py-16 lg:py-24 bg-white">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		
		<div class="flex justify-center mb-12">
			<div class="flex bg-gray-100 rounded-lg p-1">
				{#each Object.keys(tabData) as tab}
					<button
						onclick={() => setActiveTab(tab as 'Arbeitnehmer' | 'Arbeitgeber' | 'Temporärbüro')}
						class="px-6 py-3 rounded-md text-sm font-medium transition-all duration-300 {activeTab === tab 
							? 'text-white shadow-md' 
							: 'text-gray-600 hover:text-gray-900 hover:bg-gray-50'}"
						style="{activeTab === tab ? 'background: #81E6D9 0% 0% no-repeat padding-box; border-radius: 12px 0px 0px 12px; opacity: 1;' : ''}"
					>
						{tab}
					</button>
				{/each}
			</div>
		</div>

		<h2 class="text-3xl md:text-4xl lg:text-5xl font-bold text-gray-800 text-center mb-16">
			{tabData[activeTab].title}
		</h2>

		<div class="space-y-4 relative overflow-visible">
			
			<div class="relative">
				<div class="flex flex-col lg:flex-row items-center gap-8 lg:gap-16">
					<div class="flex-1 text-center lg:text-left">
						<div class="flex items-center justify-center lg:justify-start gap-4">
							<div class="w-32 h-32 flex items-center justify-center">
								<span class="text-8xl font-normal text-gray-500" style="text-align: center; font: normal normal normal 130px/156px Lato; letter-spacing: 0px; color: #718096; opacity: 1;">{tabData[activeTab].step1.number}</span>
							</div>
							<h3 class="text-xl md:text-2xl font-semibold" style="color: #718096;">
								{tabData[activeTab].step1.title}
							</h3>
						</div>
					</div>

					<div class="flex-1 flex justify-center">
						<div class="relative w-80 h-80 lg:w-96 lg:h-96">
							<img 
								src={tabData[activeTab].step1.image} 
								alt="Step 1 illustration" 
								class="w-full h-full object-contain"
							/>
						</div>
					</div>
				</div>
			</div>
			<div class="relative overflow-hidden">
				<div class="absolute inset-0 w-full" style="height: 370px; background: transparent linear-gradient(104deg, #E6FFFA 0%, #EBF4FF 100%) 0% 0% no-repeat padding-box; opacity: 1; z-index: 0;">
					<svg class="absolute inset-0 w-full h-full" viewBox="0 0 100 100" preserveAspectRatio="none">
						<path d="M0,0 Q25,15 50,10 T100,0 L100,100 Q75,85 50,90 T0,100 Z" fill="url(#wavy-gradient)" />
						<defs>
							<linearGradient id="wavy-gradient" x1="0%" y1="0%" x2="100%" y2="0%">
								<stop offset="0%" style="stop-color:#E6FFFA;stop-opacity:1" />
								<stop offset="100%" style="stop-color:#EBF4FF;stop-opacity:1" />
							</linearGradient>
						</defs>
					</svg>
				</div>
				
				<div class="relative py-12 px-8" style="z-index: 1;">
					<div class="flex flex-col lg:flex-row-reverse items-center gap-8 lg:gap-16">
						<div class="flex-1 text-center lg:text-left">
							<div class="flex items-center justify-center lg:justify-start gap-4">
								<div class="w-32 h-32 flex items-center justify-center">
									<span class="text-8xl font-normal text-gray-500" style="text-align: center; font: normal normal normal 130px/156px Lato; letter-spacing: 0px; color: #718096; opacity: 1;">{tabData[activeTab].step2.number}</span>
								</div>
								<h3 class="text-xl md:text-2xl font-semibold" style="color: #718096;">
									{tabData[activeTab].step2.title}
								</h3>
							</div>
						</div>

						<div class="flex-1 flex justify-center">
							<div class="relative w-80 h-80 lg:w-96 lg:h-96">
								<img 
									src={tabData[activeTab].step2.image} 
									alt="Step 2 illustration" 
									class="w-full h-full object-contain"
								/>
							</div>
						</div>
					</div>
				</div>
			</div>
			<div class="relative">
				<div class="flex flex-col lg:flex-row items-center gap-8 lg:gap-16">
					<div class="flex-1 text-center lg:text-left">
						<div class="flex items-center justify-center lg:justify-start gap-4">
							<div class="w-32 h-32 rounded-full flex items-center justify-center" style="background: #F7FAFC 0% 0% no-repeat padding-box; opacity: 1;">
								<span class="text-8xl font-normal text-gray-500" style="text-align: center; font: normal normal normal 130px/156px Lato; letter-spacing: 0px; color: #718096; opacity: 1;">{tabData[activeTab].step3.number}</span>
							</div>
							<h3 class="text-xl md:text-2xl font-semibold" style="color: #718096;">
								{tabData[activeTab].step3.title}
							</h3>
						</div>
					</div>

					<div class="flex-1 flex justify-center">
						<div class="relative w-80 h-80 lg:w-96 lg:h-96">
							<img 
								src={tabData[activeTab].step3.image} 
								alt="Step 3 illustration" 
								class="w-full h-full object-contain"
							/>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>