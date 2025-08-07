<template>
<v-container>


	<div class="scheme">
		<p @click="reactToPress">
			{{ d }}
		</p>
		<svg version="1.1"
		xmlns="http://www.w3.org/2000/svg"
		width="100%"
		>
			<!-- здесь будет улица как подложка, ведь её мы не касаемся -->
			<!-- <image 
				transform="translate(100 0)
				rotate(0)"
				href="../assets/svgMapComponents/streets.svg"
				class="hover-light-up"
			/> -->
		
			<!-- корпус 1 -->
			<polygon  
				points="
						0 	0 
						200 0 
						200 100
						0	100
						0	0
						20	0
						20	80
						180 80
						180	20
						0 	20
				" 
				fill="blue" 
				stroke-width="0" 
				class="hover-light-up"
				@click="reactToPress(1)"
			/><text 
				text-anchor="middle"  
				alignment-baseline="middle" 
				x="100" y="120"
				class="hover-light-up"
				@click="reactToPress(1)"
			>корпус 1
			</text>
			
			<!-- корпус 2 -->
			<polygon  
				transform="translate(300 0)"
				points="
						0 	0 
						200 0 
						200 100
						0	100
						0	0
						20	0
						20	80
						180 80
						180	20
						0 	20
				" 
				fill="blue" 
				stroke-width="1" 
				class="hover-light-up"
				@click="reactToPress(2)"
			/><text 
				class="hover-light-up"
				text-anchor="middle"  
				alignment-baseline="middle" 
				x="400" y="120"
				@click="reactToPress(2)"
			>корпус 2
			</text>

			<!-- корпус 3 -->
			<polygon  
				transform="translate(600 0)"
				points="
						0 	0 
						200 0 
						200 100
						0	100
						0	0
						20	0
						20	80
						180 80
						180	20
						0 	20
				" 
				fill="blue" 
				stroke-width="1" 
				class="hover-light-up"
				@click="reactToPress(3)"
			/><text 
				class="hover-light-up"
				text-anchor="middle"  
				alignment-baseline="middle" 
				x="700" y="120"
				@click="reactToPress(3)"
			>корпус 3
			</text>
		</svg>
		
	</div>
	<div class="btns">
		<v-text-field
			v-model="startFrame"
			label="номер корпуса начала"
			type="number"
		></v-text-field>
		<v-text-field
			v-model="finishFrame"
			label="номер корпуса конца"
			type="number"
		></v-text-field>
		<v-btn @click="drawRoute(startFrame, finishFrame)">тестовая отрисовка маршрута от {{ startFrame }} до {{ finishFrame }}</v-btn>
		<p>выбранный маршрут {{ selectedRouteId }}</p>
		<p>
			его содержание: 
			{{ (
				selectedRouteIndex>=0 
				? `старт: ${routesList[selectedRouteIndex].start} финиш: ${routesList[selectedRouteIndex].finish}` 
				: '--не выбрано маршрута'
			) }}
		</p>
	</div>
	
</v-container>
</template>
  
<script>
export default {
	name: 'RutMap',

	data () {
	return {
		d: 0,
		startMark: false,
		startFrame: 1,
		finishFrame: 2,
		selectedRouteId: 'none',
		selectedRouteIndex: -1,

		routesList:[
				{
					start: 1,
					finish: 2,
					routeId: "route_1_2"
				},
				{
					start: 1,
					finish: 3,
					routeId: "route_1_3"
				},
				{
					start: 2,
					finish: 3,
					routeId: "route_2_3"
				},
				{
					start: 1,
					finish: 5,
					routeId: "route_1_5"
				},
				{
					start: 1,
					finish: 6,
					routeId: "route_1_6"
				},
				{
					start: 1,
					finish: 7,
					routeId: "route_1_7"
				},
				{
					start: 1,
					finish: 8,
					routeId: "route_1_8"
				},
				{
					start: 1,
					finish: 9,
					routeId: "route_1_9"
				},
				{
					start: 1,
					finish: 10,
					routeId: "route_1_10"
				},
				{
					start: 1,
					finish: 11,
					routeId: "route_1_11"
				},
				// ................
				{
					start: 10,
					finish: 14,
					routeId: "route_120"
				}
			// Считаем, что маршруты из корпуса x1 в х2
			// идентичен маршруту из х2 в х1.
			// То есть маршрут ненаправленный или двухсторонний
			]
		
	}
	},
	methods: {
		reactToPress(i){
			this.d=i
			if(!this.startMark){
				this.startMark = true
				this.startFrame = i
				return
			} else {
				this.startMark = false
				this.finishFrame = i
				return
			}
		},
		/**
		 * 
		 * @param {int} startFrame 	- номер корпуса, 
		 * 							  откуда маршрут начинается
		 * @param {int} finishFrame - номер корпуса,
		 * 							  где маршрут закончится
		 */
		drawRoute(startFrame, finishFrame){
			// у нас есть какая-то база маршрутов, 
			// где каждой линии дан свой идентификатор.
			// Все маршруты изначально невидимы.
			// Когда нужно вывести один маршрут, делаем его видимым
			// const routesList = [
			// 	{
			// 		start: 1,
			// 		finish: 2,
			// 		routeId: "route_1"
			// 	},
			// 	{
			// 		start: 1,
			// 		finish: 3,
			// 		routeId: "route_2"
			// 	},
			// 	{
			// 		start: 1,
			// 		finish: 4,
			// 		routeId: "route_3"
			// 	},
			// 	// ......
			// 	{
			// 		start: 10,
			// 		finish: 14,
			// 		routeId: "route_120"
			// 	}
			// // Считаем, что маршруты из корпуса x1 в х2
			// // идентичен маршруту из х2 в х1.
			// // То есть маршрут ненаправленный или двухсторонний
			// ]
			var routeId = 0
			this.selectedRouteId = 'none'
			this.selectedRouteIndex = -1
			console.log('start')
			// скрываем все маршруты (чтобы применение 
			// функции несколько раз подряд не приводило к
			// отрисовке старых маршутов вместе с новыми)

			for(var i=0;i<this.routesList.length;i++){
				console.log(i, this.routesList.length, this.routesList[i])
				if(
					(
						(this.routesList[i].start==startFrame)
						&&(this.routesList[i].finish==finishFrame)
					) || (
						(this.routesList[i].start==finishFrame)
						&&(this.routesList[i].finish==startFrame)
					)
				){
					routeId = this.routesList[i].routeId
					this.selectedRouteIndex = i
					break
				}
			}
			console.log(routeId)
			this.selectedRouteId = routeId
			// любым доступным образом высвечиваем (меняем стиль)
			// выбранному маршруту. Я делал с помощью наложения фильтра
			// document.getElementById(routeId).style.filter = 
			// `invert(50%) sepia(100%) saturate(10000%) hue-rotate(60deg) brightness(200%)`
			console.log('finish')


			
		}
	}
}
</script>
<style>
.hover-light-up:hover{
	filter:invert(50%) sepia(100%) saturate(10000%) hue-rotate(60deg) contrast(100%) brightness(200%);
}
</style>
  