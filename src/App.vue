<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface Tema {
    numero: number
    titulo: string
    subtemas: string[]
}

interface Seccion {
    nombre: string
    temas: Tema[]
}

const STORAGE_KEY = 'autoprado_a2_seleccion'

const categoriaA2: Seccion[] = [
    {
        nombre: 'GENERALES',
        temas: [
            {
                numero: 1,
                titulo: 'Las vías, sus funciones y los riesgos asociados',
                subtemas: [
                    'ciclo infraestructura',
                    'carriles de tráfico mixto, carriles preferenciales y carriles exclusivos',
                ],
            },
            {
                numero: 2,
                titulo: 'Las víctimas de accidente de tránsito',
                subtemas: ['visión cero'],
            },
            {
                numero: 3,
                titulo: 'Señales de tránsito, sus clases y prelación',
                subtemas: [
                    'nomenclatura rural y urbana',
                    'glorietas',
                ],
            },
            {
                numero: 4,
                titulo: 'Respeto en los lugares exclusivo o preferenciales para la circulación',
                subtemas: ['usuarios vulnerables y su prelación'],
            },
            {
                numero: 5,
                titulo: 'Conducción preventiva, conductas apropiadas e inapropiadas de los actores de la vía',
                subtemas: [],
            },
            {
                numero: 6,
                titulo: 'la movilidad segura y sostenible',
                subtemas: ['restricciones específicas en la movilidad en la ciudad'],
            },
            {
                numero: 7,
                titulo: 'El alcohol y otras sustancias perjudiciales en la conducción',
                subtemas: ['autorregulación'],
            },
            {
                numero: 8,
                titulo: 'Estructura de código nacional de tránsito',
                subtemas: ['documentos obligatorios'],
            },
            {
                numero: 9,
                titulo: 'Autoridades de tránsito',
                subtemas: [
                    'adelantamiento a usuarios vulnerables',
                    'uso de luces para aumentar la visibilidad de la motocicleta y uso de prendas reflectivas',
                    'sistemas de retención infantil',
                ],
            },
            {
                numero: 10,
                titulo: 'Revisión preoperacional del vehículo',
                subtemas: ['procedimientos técnicos'],
            },
            {
                numero: 11,
                titulo: 'La velocidad en los diferentes tipos de vías',
                subtemas: ['conducción preventiva'],
            },
            {
                numero: 12,
                titulo: 'Omisión de socorro',
                subtemas: [
                    'equipo de prevención',
                    'siniestro vial y protocolo de intervención P.A.S',
                ],
            },
            {
                numero: 13,
                titulo: 'Elementos de seguridad activa del vehículo y tecnologías para la conducción segura',
                subtemas: [
                    'elementos segura',
                    'elementos de seguridad pasiva y tecnología para la conducción segura',
                ],
            },
        ],
    },
    {
        nombre: 'TALLERES',
        temas: [
            {
                numero: 1,
                titulo: 'Taller para solucionar las averías más frecuentes del vehículo',
                subtemas: [
                    'reconocimiento del vehículo',
                    'sistema del vehículo',
                ],
            },
            {
                numero: 2,
                titulo: 'Taller para solucionar las averías más frecuentes del vehículo',
                subtemas: [
                    'conducción eficiente',
                    'curvas de rendimiento del motor',
                ],
            },
        ],
    },
]

const seleccionadas = ref<Set<string>>(new Set())

function clave(seccion: string, idx: number): string {
    return `${seccion}-${idx}`
}

function estaSeleccionada(seccion: string, idx: number): boolean {
    return seleccionadas.value.has(clave(seccion, idx))
}

function toggle(seccion: string, idx: number) {
    const key = clave(seccion, idx)
    const nuevo = new Set(seleccionadas.value)
    if (nuevo.has(key)) {
        nuevo.delete(key)
    } else {
        nuevo.add(key)
    }
    seleccionadas.value = nuevo
    localStorage.setItem(STORAGE_KEY, JSON.stringify([...nuevo]))
}

onMounted(() => {
    const guardado = localStorage.getItem(STORAGE_KEY)
    if (guardado) {
        seleccionadas.value = new Set(JSON.parse(guardado))
    }
})

function resetear() {
    if (confirm('¿Estás seguro de que deseas borrar todas las selecciones?')) {
        seleccionadas.value = new Set()
        localStorage.removeItem(STORAGE_KEY)
    }
}
</script>

<template>
    <div class="page">
        <h1 class="title">CATEGORÍA A2</h1>
        <button class="btn-reset" @click="resetear">Reiniciar selección</button>
        <table class="table">
            <tbody>
                <template v-for="seccion in categoriaA2" :key="seccion.nombre">
                    <tr class="section-row" :class="seccion.nombre === 'GENERALES' ? 'row-blue' : 'row-amber'">
                        <td colspan="2">{{ seccion.nombre }}</td>
                    </tr>
                    <tr
                        v-for="(tema, idx) in seccion.temas"
                        :key="`${seccion.nombre}-${idx}`"
                        class="data-row"
                        :class="{ selected: estaSeleccionada(seccion.nombre, idx) }"
                        @click="toggle(seccion.nombre, idx)"
                    >
                        <td class="num">{{ idx + 1 }}.</td>
                        <td class="topic">
                            {{ tema.titulo }}
                            <span v-if="tema.subtemas.length" class="subs"> + {{ tema.subtemas.join(' + ') }}</span>
                        </td>
                    </tr>
                </template>
            </tbody>
        </table>
    </div>
</template>

<style scoped>
.page {
    width: 100%;
    max-height: 100vh;
    overflow-y: auto;
    padding: 1rem 4vw;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    color: #1a1a1a;
    box-sizing: border-box;
}

.title {
    text-align: center;
    font-size: 1.1rem;
    font-weight: 800;
    margin: 0 0 0.5rem;
    letter-spacing: 2px;
}

.btn-reset {
    display: block;
    margin: 0 auto 0.5rem;
    padding: 0.3rem 1rem;
    font-size: 0.75rem;
    font-weight: 600;
    color: #fff;
    background-color: #dc2626;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    transition: background-color 0.15s;
}

.btn-reset:hover {
    background-color: #b91c1c;
}

.table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.85rem;
    line-height: 1.35;
}

.section-row td {
    font-weight: 700;
    color: #fff;
    padding: 0.3rem 0.6rem;
    letter-spacing: 1px;
    font-size: 0.9rem;
}

.row-blue td {
    background-color: #2d7a3a;
}

.row-amber td {
    background-color: #2d7a3a;
}

.table tr:not(.section-row) {
    border-bottom: 1px solid #e5e7eb;
}

.data-row {
    cursor: pointer;
    transition: background-color 0.15s;
}

.data-row:hover {
    background-color: #f3f4f6;
}

.data-row.selected {
    background-color: #bbf7d0;
}

.data-row.selected:hover {
    background-color: #a7f3d0;
}

.num {
    font-weight: 700;
    color: #374151;
    width: 2rem;
    vertical-align: top;
    padding: 0.25rem 0 0.25rem 0.5rem;
    white-space: nowrap;
}

.topic {
    padding: 0.25rem 0.5rem;
    color: #111827;
    vertical-align: top;
}

.subs {
    color: #6b7280;
}

@media (max-width: 768px) {
    .title {
        font-size: 1rem;
    }

    .table {
        font-size: 1rem;
    }
}
</style>
