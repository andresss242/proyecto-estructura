# proyecto-estructura

avances del modulo para filtrar calles de las mas segura a la mas insegura 
se inicio con ciudades basicas y con unos barrios que segun noticias y articulos se consideran los mas "inseguros" es algo tedioso buscarlos ya que no hay un registro de dichas
calles o barrios en colombia, y por ende nos toca buscarlos por noticias o articulos en internet 

A continuacion dejo el codigo que se esta usando como base para este "filtro" por asi decirlo 


// Estructura de datos: Ciudades colombianas, barrios y niveles de peligrosidad
const ciudades = {
    "Bogotá": [
        { Barrio: "Ciudad Bolívar", nivelpeligro: "Alto" },
        { Barrio: "San Cristóbal", nivelpeligro: "Alto" },
        { Barrio: "Suba", nivelpeligro: "Moderado" },
        { Barrio: "Chapinero", nivelpeligro: "Bajo" }
    ],
    "Medellín": [
        { Barrio: "Comuna 13", nivelpeligro: "Alto" },
        { Barrio: "Comuna 8", nivelpeligro: "Alto" },
        { Barrio: "El Poblado", nivelpeligro: "Bajo" },
        { Barrio: "La Candelaria", nivelpeligro: "Moderado" }
    ],
    "Cali": [
        { Barrio: "Siloé", nivelpeligro: "Alto" },
        { Barrio: "El Meléndez", nivelpeligro: "Moderado" },
        { Barrio: "San Fernando", nivelpeligro: "Bajo" },
        { Barrio: "Buenaventura", nivelpeligro: "Alto" }
    ],
    "Barranquilla": [
        { Barrio: "La Loma", nivelpeligro: "Alto" },
        { Barrio: "El Bosque", nivelpeligro: "Moderado" },
        { Barrio: "Centro Histórico", nivelpeligro: "Bajo" }
    ],
    "Cartagena": [
        { Barrio: "El Pozón", nivelpeligro: "Alto" },
        { Barrio: "La Heroica", nivelpeligro: "Moderado" },
        { Barrio: "Bocagrande", nivelpeligro: "Bajo" }
    ]
};

// Solicitar al usuario que ingrese el nombre de la ciudad
const ciudad = prompt('Ingresa el nombre de la ciudad para consultar los barrios peligrosos (Ejemplo: Bogotá, Medellín, Cali, Barranquilla, Cartagena):').trim();

// Verificar si la ciudad existe en los datos
if (!ciudades[ciudad]) {
    console.log(`No se encontraron datos para la ciudad "${ciudad}".`);
} else {
    // Filtrar los barrios peligrosos (nivel "Alto")
    const zonapeligrosa = ciudades[ciudad].filter(Barrio => Barrio.nivelpeligro === 'Alto');

    if (zonapeligrosa.length === 0) {
        console.log(`No se encontraron zonas peligrosas en "${ciudad}".`);
    } else {
        console.log(`Zonas peligrosas en ${ciudad}:`);
        zonapeligrosa.forEach(Barrio => {
            console.log(`- Barrio: ${Barrio.Barrio} (Nivel de Peligrosidad: ${Barrio.nivelpeligro})`);
        });
    }
}
