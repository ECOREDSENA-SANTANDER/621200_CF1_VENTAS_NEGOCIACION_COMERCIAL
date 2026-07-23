<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
  
      #Actividad                
        <ActividadController :cuestionario="cuestionario"/>
  
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'
export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    cuestionario: {
      tema: 'Nombre del CF',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> apropiarse de los conocimientos asociados a la identificación de nichos de mercado, así como las técnicas e instrumentos de recolección de datos para crear una base de datos necesarios para el manejo de los mercados y grupo de clientes potenciales.',
      titulo_aprobado: '¡BUEN TRABAJO!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      barajarPreguntas: true,
      preguntas: [
        {
          id: 1,
          texto: '¿Qué es el mercadeo?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Proceso de identificar, satisfacer y mantener las necesidades de los clientes.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Estrategia para reducir costos de producción.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Actividad destinada únicamente a vender productos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Método para controlar la competencia.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 2,
          texto: '¿Cuál es el objetivo principal de comprender al cliente?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Incrementar la producción.', esCorrecta: false },
            { id: 'b', texto: 'Reducir los precios.', esCorrecta: false },
            {
              id: 'c',
              texto:
                'Conocer sus necesidades, deseos y comportamientos de compra.',
              esCorrecta: true,
            },
            { id: 'd', texto: 'Eliminar la competencia.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 3,
          texto: '¿Qué elemento NO hace parte de la mezcla de mercadeo?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Producto.', esCorrecta: false },
            { id: 'b', texto: 'Precio.', esCorrecta: false },
            { id: 'c', texto: 'Plaza.', esCorrecta: false },
            { id: 'd', texto: 'Contabilidad.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 4,
          texto:
            '¿Qué representa el componente "Producto" dentro de la mezcla de mercadeo?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La promoción realizada por la empresa.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Los bienes o servicios ofrecidos para satisfacer necesidades.',
              esCorrecta: true,
            },
            { id: 'c', texto: 'El costo de fabricación.', esCorrecta: false },
            { id: 'd', texto: 'Los impuestos aplicados.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 5,
          texto: '¿Cuál es la función principal de la fijación de precios?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Distribuir mercancías.', esCorrecta: false },
            { id: 'b', texto: 'Diseñar el producto.', esCorrecta: false },
            { id: 'c', texto: 'Realizar publicidad.', esCorrecta: false },
            {
              id: 'd',
              texto: 'Determinar el valor monetario que pagará el cliente.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 6,
          texto: '¿Qué son los canales de distribución?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Medios utilizados para llevar productos al consumidor final.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Métodos para promocionar productos.',
              esCorrecta: false,
            },
            { id: 'c', texto: 'Sistemas de producción.', esCorrecta: false },
            {
              id: 'd',
              texto: 'Estrategias de financiamiento.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 7,
          texto:
            '¿Cuál es la diferencia entre venta al por mayor y al por menor?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'No existe diferencia.', esCorrecta: false },
            {
              id: 'b',
              texto:
                'La venta al por mayor se realiza en grandes cantidades y la venta al por menor directamente al consumidor.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'La venta al por menor es más económica.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'La venta al por mayor es exclusiva para exportación.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 8,
          texto: '¿Cuál es el propósito de la comunicación en mercadeo?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Aumentar los costos de producción.',
              esCorrecta: false,
            },
            { id: 'b', texto: 'Reducir inventarios.', esCorrecta: false },
            {
              id: 'c',
              texto:
                'Informar, persuadir y recordar al cliente sobre productos o servicios.',
              esCorrecta: true,
            },
            { id: 'd', texto: 'Controlar proveedores.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 9,
          texto: '¿Qué es un mercado?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Un sistema financiero.', esCorrecta: false },
            {
              id: 'b',
              texto:
                'Conjunto de compradores y vendedores que intercambian bienes y servicios.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Un lugar físico exclusivamente.',
              esCorrecta: false,
            },
            { id: 'd', texto: 'Una empresa comercial.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 10,
          texto: '¿Cuál es un ejemplo de mercado de consumo?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Empresas que venden maquinaria industrial.',
              esCorrecta: false,
            },
            { id: 'b', texto: 'Gobierno nacional.', esCorrecta: false },
            {
              id: 'c',
              texto: 'Organizaciones sin ánimo de lucro.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Personas que compran productos para uso personal o familiar.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 11,
          texto: '¿Qué busca una estrategia de mercado?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Alcanzar objetivos comerciales mediante acciones planificadas.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Disminuir la calidad del producto.',
              esCorrecta: false,
            },
            { id: 'c', texto: 'Eliminar competidores.', esCorrecta: false },
            { id: 'd', texto: 'Reducir la producción.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 12,
          texto: '¿Qué indica la participación de mercado?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'El número de empleados de una empresa.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'La cantidad de productos fabricados.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'El porcentaje de ventas que posee una empresa dentro de un mercado.',
              esCorrecta: true,
            },
            { id: 'd', texto: 'El valor de sus activos.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 13,
          texto: '¿Cuál es el primer paso para definir un mercado?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Diseñar publicidad.', esCorrecta: false },
            { id: 'b', texto: 'Fijar precios.', esCorrecta: false },
            {
              id: 'c',
              texto: 'Identificar las necesidades que se desean satisfacer.',
              esCorrecta: true,
            },
            { id: 'd', texto: 'Contratar personal.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 14,
          texto: '¿Qué es la segmentación de mercado?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Aumentar precios.', esCorrecta: false },
            {
              id: 'b',
              texto:
                'Dividir un mercado en grupos con características similares.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Reducir el tamaño de la empresa.',
              esCorrecta: false,
            },
            { id: 'd', texto: 'Eliminar productos.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 15,
          texto:
            '¿Cuál es una base común para segmentar mercados de consumo masivo?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Nivel de producción.', esCorrecta: false },
            {
              id: 'b',
              texto: 'Edad, género, ingresos o ubicación geográfica.',
              esCorrecta: true,
            },
            { id: 'c', texto: 'Tipo de maquinaria.', esCorrecta: false },
            { id: 'd', texto: 'Número de empleados.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 16,
          texto:
            '¿Qué requisito debe cumplir un segmento de mercado para ser efectivo?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Tener pocos consumidores.', esCorrecta: false },
            {
              id: 'b',
              texto: 'Ser difícil de identificar.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Ser medible, accesible y rentable.',
              esCorrecta: true,
            },
            { id: 'd', texto: 'Ser muy pequeño.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 17,
          texto:
            '¿Qué estrategia de cobertura consiste en atender un solo segmento de mercado?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: '<i>Marketing</i> masivo.', esCorrecta: false },
            {
              id: 'b',
              texto: '<i>Marketing</i> diferenciado.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: '<i>Marketing</i> concentrado.',
              esCorrecta: true,
            },
            { id: 'd', texto: '<i>Marketing</i> global.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 18,
          texto: '¿Cuál es uno de los pasos para segmentar un mercado?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Reducir precios.', esCorrecta: false },
            { id: 'b', texto: 'Incrementar impuestos.', esCorrecta: false },
            {
              id: 'c',
              texto:
                'Identificar variables de segmentación y seleccionar el mercado objetivo.',
              esCorrecta: true,
            },
            { id: 'd', texto: 'Eliminar competidores.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 19,
          texto:
            '¿Qué instrumento es común en la recolección de información de mercado?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Encuesta.', esCorrecta: true },
            { id: 'b', texto: 'Factura de venta.', esCorrecta: false },
            { id: 'c', texto: 'Orden de compra.', esCorrecta: false },
            { id: 'd', texto: 'Balance financiero.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
        {
          id: 20,
          texto: '¿Cuál es una característica de una base de datos?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Solo almacena imágenes.', esCorrecta: false },
            {
              id: 'b',
              texto: 'No permite organizar información.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Permite almacenar, organizar y consultar información de manera estructurada.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Se utiliza únicamente para contabilidad.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Se evidencia un adecuado dominio de los fundamentos de la Identificación de nichos de mercado.',
          mensaje_incorrecto:
            'Se recomienda revisar nuevamente los contenidos del componente formativo Identificación de nichos de mercado.',
        },
      ],
      mensaje_final_aprobado: 'Ha superado la actividad.',
      mensaje_final_reprobado:
        'Le recomendamos volver a revisar el componente formativo e intentar nuevamente la actividad didáctica.',
    },
  }),
}
</script>
