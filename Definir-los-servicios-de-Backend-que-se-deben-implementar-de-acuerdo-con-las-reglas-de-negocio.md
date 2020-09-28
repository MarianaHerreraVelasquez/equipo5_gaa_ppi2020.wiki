* db.json:

{
  "Registro": [
    {
      "id": "registro1",
      "Nombres": "Jorge Enrique",
      "Apellidos": "Grisales Jaramillo",
      "Correo_ElectrÃ³nico": "jorge.jaramillo@gmail.com",
      "ContraseÃ±a": "123jgj",
      "Direccion": "Choco, cra 34b #45-28",
      "Rol": "USUARIO"
    },
    {
      "id": "registro2",
      "Nombre": "Peter",
      "Apellidos": "Shelley",
      "Correo_ElectrÃ³nico": "pitshelley@hotmail.com",
      "ContraseÃ±a": "shelley34567",
      "Direccion": "Avenida bogota 32 #67-23 tercer piso",
      "Rol": "GERENTE"
    },
    {
      "id": "registro3",
      "Nombre": "Mariana",
      "Apellidos": "Triana Vasquez",
      "Correo_ElectrÃ³nico": "maritriana@yahoo.com",
      "ContraseÃ±a": "triana271994",
      "Direccion": "Medellin, Aranjuez, Calle 92 #12-27",
      "Rol": "USUARIO"
    },
    {
      "id": "registro4",
      "Nombre": "Milena",
      "Apellidos": "Munera Gil",
      "Correo_ElectrÃ³nico": "milemunera89@gmail.com",
      "ContraseÃ±a": "435678921",
      "Direccion": "Medellin, poblado, pricnipal, edificio ramsterdam #45",
      "Rol": "USUARIO"
    },
    {
      "id": "registro5",
      "Nombre": "Jose",
      "Apellidos": "Montes Muñoz",
      "Correo_ElectrÃ³nico": "susojose@gmail.com",
      "ContraseÃ±a": "suso177",
      "Direccion": "Cali, parque juarez #45-23a",
      "Rol": "USUARIO"
    }
   ]
}

* {
"Restaurante":[
  {
    "id": 1,
    "Restaurante": "McDonalds",
    "Establecimientos en Colombia": 80,
    "Menús": 4,
    "Ranking": 1
  },
  {
    "id": 2,
    "Restaurante": "Taco Bell",
    "Establecimientos en Colombia": 34,
    "Menús": 2,
    "Ranking": 11
  },
  {
    "id": 3,
    "Restaurante": "Subway",
    "Establecimientos en Colombia": 80,
    "Menús": 4,
    "Ranking": 4
  },
  {
    "id": 4,
    "Restaurante": "Burger King",
    "Establecimientos en Colombia": 79,
    "Menús": 3,
    "Ranking": 2
  },
  {
    "id": 5,
    "Restaurante": "KFC",
    "Establecimientos en Colombia": 67,
    "Menús": 2,
    "Ranking": 3
  }
]

* export default class Cliente {
    constructor(nombre, apellido, edad){
        this.nombre=nombre;
        this.apellido=apellido;
        this.edad=edad;
    }// fin del constructor

    Ingresar() {
        console.log(`Introduce tu nombre y ${this.nombre}, ${this.apellido}, edad: ${this.edad}`);
        return this;
    }// fin Ingresar

    Procesar() {
        console.log('Se están procesando tus datos. Espera un momento...');
        return this;
    }// fin Procesar

    Registrar() {
        console.log('Validando tus datos...');
        console.log('¡Te has registrado!');
        return this;
    }// fin Registrar

}// fin de la clase


// Declaración de un objeto 
const usuarioNuevo= new Cliente ("Jorge", "Grisales", "27");
console.log(usuarioNuevo.Ingresar());
console.log(usuarioNuevo.Procesar());
console.log(usuarioNuevo.Registrar());