    <template>
    <div class="home">
        <!-- Header -->
        <header class="home__header">
        <h1>Sistema de Gestión de Recursos Humanos</h1>
        <p>Panel principal</p>
        </header>

        <!-- Contenido principal -->
        <section class="home__content">
        <div class="card" v-for="card in cards" :key="card.title">
            <h3>{{ card.title }}</h3>
            <p>{{ card.description }}</p>
            <button @click="goTo(card.route)">Ir</button>
        </div>
        </section>
    </div>
    </template>

    <script>
    export default {
    name: "Home",
    data() {
        return {
        cards: [
            {
            title: "Empleados",
            description: "Gestión de empleados",
            route: "/empleados"
            },
            {
            title: "Asistencia",
            description: "Control de asistencia",
            route: "/asistencia"
            },
            {
            title: "Planillas",
            description: "Gestión de pagos",
            route: "/planillas"
            }
        ]
        }
    },
    methods: {
        goTo(route) {
        this.$router.push(route)
        }
    }
    }
    </script>

    <style scoped>
    .home {
    padding: 20px;
    }

    .home__header {
    margin-bottom: 20px;
    }

    .home__header h1 {
    font-size: 28px;
    margin-bottom: 5px;
    }

    .home__content {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 15px;
    }

    .card {
    background: #f5f5f5;
    padding: 15px;
    border-radius: 10px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    .card h3 {
    margin-bottom: 10px;
    }

    .card button {
    margin-top: 10px;
    padding: 8px 12px;
    border: none;
    background: #42b983;
    color: white;
    border-radius: 5px;
    cursor: pointer;
    }

    .card button:hover {
    background: #369870;
    }
    </style>