/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Main.java to edit this template
 */
package aqui_estan_los_18_ejercicios;

import java.awt.HeadlessException;
import javax.swing.JOptionPane;
import java.time.LocalDate;
import java.time.Period;

/**
 *
 * @author Andrew
 */
public class Aqui_estan_los_18_ejercicios_con_popas {

    public static boolean esPalindromo(String palabra) {
        String palabraLimpia = palabra.replaceAll("[^a-zA-Z0-9]", "").toLowerCase();
        String reverso = new StringBuilder(palabraLimpia).reverse().toString();
        return palabraLimpia.equals(reverso);
    }

    private static boolean esCapicua(long numero) {
        long original = numero;
        long invertido = 0;

        while (numero > 0) {
            long digito = numero % 10;
            invertido = invertido * 10 + digito;
            numero /= 10;
        }

        return original == invertido;
    }

    public static void main(String[] args) {

        String usuarioCorrecto = "cami";
        String claveCorrecta = "1234";

        String usuario;
        String clave;

        int exit = 0;

        do {
            usuario = JOptionPane.showInputDialog(
                    null,
                    "Ingrese su usuario",
                    "Usuario",
                    JOptionPane.WARNING_MESSAGE
            );

            clave = JOptionPane.showInputDialog(
                    null,
                    "Ingrese su contraseña",
                    "Contraseña",
                    JOptionPane.INFORMATION_MESSAGE
            );

            if (usuario.equalsIgnoreCase(usuarioCorrecto) && clave.equals(claveCorrecta)) {
                JOptionPane.showMessageDialog(
                        null,
                        "Inicio de sesión correcto",
                        "LOGIN",
                        JOptionPane.INFORMATION_MESSAGE
                );

                exit = 1;

            } else {
                JOptionPane.showMessageDialog(
                        null,
                        "Usuario o contraseña incorrectos",
                        "ERROR",
                        JOptionPane.ERROR_MESSAGE
                );
            }

        } while (exit == 0);

        int mennu = 0;

        do {
            try {
                String input = JOptionPane.showInputDialog("""
                                                   Seleccione la operación:
                                                   1. Par o impar
                                                   2. Promedio de notas
                                                   3. Calcular el IMC
                                                   4. Palabra palindromo
                                                   5. Identidicar cuadrilatero
                                                   6. Identidica tipo de triangulo
                                                   7. Calcular Edad
                                                   8. Horoscopo
                                                   9. Velocidad, tiempo, distancia
                                                   10. Numero primo
                                                   11. Clasificacion por edad
                                                   12. Tablas de multiplicar
                                                   13. Area del circulo
                                                   14. Area del cuadrilatero
                                                   15. Volumen de una esfera
                                                   16. Volumen de una piramide
                                                   17. Numero Capicua
                                                   18. Hipotenusa
                                                   19. Salir
                                                   """);

                if (input == null) {
                    break;
                }

                mennu = Integer.parseInt(input);

                switch (mennu) {

                    case 1 -> {
                        int numero = Integer.parseInt(
                                JOptionPane.showInputDialog("Ingrese un número:")
                        );

                        if (numero % 2 == 0) {
                            JOptionPane.showMessageDialog(null, "El Número es par");
                        } else {
                            JOptionPane.showMessageDialog(null, "El Número es impar");
                        }
                    }

                    case 2 -> {

                        double porcentaje1 = 0.30;
                        double porcentaje2 = 0.20;
                        double porcentaje3 = 0.05;
                        double porcentaje4 = 0.05;
                        double porcentaje5 = 0.40;

                        double nota1, nota2, nota3, nota4, nota5;

                        do {
                            nota1 = Double.parseDouble(JOptionPane.showInputDialog("Ingrese TC (0 a 5):"));
                        } while (nota1 < 0 || nota1 > 5);

                        do {
                            nota2 = Double.parseDouble(JOptionPane.showInputDialog("Ingrese Pics (0 a 5):"));
                        } while (nota2 < 0 || nota2 > 5);

                        do {
                            nota3 = Double.parseDouble(JOptionPane.showInputDialog("Ingrese Autoevaluación (0 a 5):"));
                        } while (nota3 < 0 || nota3 > 5);

                        do {
                            nota4 = Double.parseDouble(JOptionPane.showInputDialog("Ingrese Coevaluación (0 a 5):"));
                        } while (nota4 < 0 || nota4 > 5);

                        do {
                            nota5 = Double.parseDouble(JOptionPane.showInputDialog("Ingrese Parcial (0 a 5):"));
                        } while (nota5 < 0 || nota5 > 5);

                        double totalNota = (nota1 * porcentaje1)
                                + (nota2 * porcentaje2)
                                + (nota3 * porcentaje3)
                                + (nota4 * porcentaje4)
                                + (nota5 * porcentaje5);

                        String mensaje = "Nota final: " + totalNota + "\n";

                        if (totalNota >= 3.0) {
                            mensaje += "Aprobó la materia";
                        } else {
                            mensaje += "No aprobó";
                        }

                        JOptionPane.showMessageDialog(null, mensaje);
                    }

                    case 3 -> {
                        double peso, altura, imc;

                        do {
                            peso = Double.parseDouble(
                                    JOptionPane.showInputDialog("Ingrese su peso (KG): "));
                        } while (peso <= 0);

                        do {
                            altura = Double.parseDouble(
                                    JOptionPane.showInputDialog("Ingrese su altura (metros): "));
                        } while (altura <= 0);

                        imc = peso / (altura * altura);

                        String Batman = "su IMC es:" + imc + "\n";

                        if (imc < 18.5) {
                            Batman += "Está bajo peso";
                        } else if (imc <= 24.9) {
                            Batman += "Peso normal";
                        } else if (imc <= 29.9) {
                            Batman += "Sobrepeso";
                        } else {
                            Batman += "Obesidad";
                        }

                        JOptionPane.showMessageDialog(null, Batman);
                    }

                    case 4 -> {
                        String palabra = JOptionPane.showInputDialog("Ingrese una palabra:");
                        if (esPalindromo(palabra)) {
                            JOptionPane.showMessageDialog(null, "Es palíndromo");
                        } else {
                            JOptionPane.showMessageDialog(null, "No es palíndromo");
                        }
                    }

                    case 5 -> {

                        double lado1, lado2, lado3, lado4;

                        do {
                            lado1 = Double.parseDouble(JOptionPane.showInputDialog("Ingrese lado 1:"));
                        } while (lado1 <= 0);

                        do {
                            lado2 = Double.parseDouble(JOptionPane.showInputDialog("Ingrese lado 2:"));
                        } while (lado2 <= 0);

                        do {
                            lado3 = Double.parseDouble(JOptionPane.showInputDialog("Ingrese lado 3:"));
                        } while (lado3 <= 0);

                        do {
                            lado4 = Double.parseDouble(JOptionPane.showInputDialog("Ingrese lado 4:"));
                        } while (lado4 <= 0);

                        String cuadrilatero;

                        if (lado1 == lado2 && lado2 == lado3 && lado3 == lado4) {
                            cuadrilatero = "Cuadrado o Rombo";
                        } else if ((lado1 == lado2 && lado3 == lado4)
                                || (lado1 == lado3 && lado2 == lado4)) {
                            cuadrilatero = "Rectángulo o Romboide";
                        } else if (lado1 == lado2 || lado1 == lado3 || lado1 == lado4
                                || lado2 == lado3 || lado2 == lado4 || lado3 == lado4) {
                            cuadrilatero = "Trapecio";
                        } else {
                            cuadrilatero = "Trapezoide irregular";
                        }

                        JOptionPane.showMessageDialog(null, "Tipo: " + cuadrilatero);
                    }

                    case 6 -> {

                        double lado1, lado2, lado3;

                        do {

                            lado1 = Double.parseDouble(
                                    JOptionPane.showInputDialog("ingrese lado 1: "));

                        } while (lado1 <= 0);

                        do {
                            lado2 = Double.parseDouble(
                                    JOptionPane.showInputDialog("Ingrese lado 2: "));

                        } while (lado2 <= 0);

                        do {
                            lado3 = Double.parseDouble(
                                    JOptionPane.showInputDialog("ingrese el lado 3"));

                        } while (lado3 <= 0);

                        String ladot;

                        if (lado1 == lado2 && lado2 == lado3) {
                            ladot = " El triangulo es equilatero";

                        } else if (lado1 == lado2 || lado1 == lado3 || lado2 == lado3) {
                            ladot = "El triangulo es isosceles";
                        } else {
                            ladot = "El triangulo es escaleno";
                        }
                        JOptionPane.showConfirmDialog(null, ladot);

                    }

                    case 7 -> {

                        int dia, mes, ano;

                        do {
                            dia = Integer.parseInt(
                                    JOptionPane.showInputDialog("ingrese el día:"));

                        } while (dia <= 0 || dia > 31);

                        do {
                            mes = Integer.parseInt(
                                    JOptionPane.showInputDialog("Ingrese el mes de (1-12):"));

                        } while (mes < 1 || mes > 12);

                        do {
                            ano = Integer.parseInt(
                                    JOptionPane.showInputDialog("Ingrese el año:"));
                        } while (ano <= 0);

                        java.util.Calendar nac = java.util.Calendar.getInstance();
                        nac.set(ano, mes - 1, dia);

                        // Fecha actual
                        java.util.Calendar actual = java.util.Calendar.getInstance();

                        int años = actual.get(java.util.Calendar.YEAR) - nac.get(java.util.Calendar.YEAR);
                        int meses = actual.get(java.util.Calendar.MONTH) - nac.get(java.util.Calendar.MONTH);
                        int dias = actual.get(java.util.Calendar.DAY_OF_MONTH) - nac.get(java.util.Calendar.DAY_OF_MONTH);

                        if (dias < 0) {
                            meses--;
                            java.util.Calendar mesAnterior = (java.util.Calendar) actual.clone();
                            mesAnterior.add(java.util.Calendar.MONTH, -1);
                            int diasMesAnterior = mesAnterior.getActualMaximum(java.util.Calendar.DAY_OF_MONTH);
                            dias += diasMesAnterior;
                        }

                        if (meses < 0) {
                            años--;
                            meses += 12;
                        }

                        String mensaje;

                        if (años < 0 || años > 150) {
                            mensaje = "Error: Fecha de nacimiento inválida";
                        } else {
                            mensaje = "Tu edad es:\n"
                                    + años + " años, " + meses + " meses y " + dias + " días\n";

                            if (años < 18) {
                                mensaje += "Eres menor de edad";
                            } else if (años < 65) {
                                mensaje += "Eres adulto";
                            } else {
                                mensaje += "Eres adulto mayor";
                            }
                        }

                        JOptionPane.showMessageDialog(null, mensaje);
                    }

                    case 8 -> {

                        int diah, mesh;

                        do {
                            diah = Integer.parseInt(
                                    JOptionPane.showInputDialog("Ingrese el día de nacimiento:")
                            );
                        } while (diah <= 0 || diah > 31);

                        do {
                            mesh = Integer.parseInt(
                                    JOptionPane.showInputDialog("Ingrese el mes (1-12):")
                            );
                        } while (mesh < 1 || mesh > 12);

                        String signo;
                        String frase;

                        if ((mesh == 3 && diah >= 21) || (mesh == 4 && diah <= 19)) {
                            signo = "Aries";
                            frase = "Tendrá todo el dinero del mundo, pero hay algo que nunca podrá comprar… un dinosaurio..";
                        } else if ((mesh == 4 && diah >= 20) || (mesh == 5 && diah <= 20)) {
                            signo = "Tauro";
                            frase = "Sabes que no soy aficionado a rezar, pero si estás ahí arriba, sálvame Superman.";
                        } else if ((mesh == 5 && diah >= 21) || (mesh == 6 && diah <= 20)) {
                            signo = "Géminis";
                            frase = "“Voy a matar a Moe, wiiiii… Voy a matar a Moe, wiiiii….";
                        } else if ((mesh == 6 && diah >= 21) || (mesh == 7 && diah <= 22)) {
                            signo = "Cáncer";
                            frase = "Horóscopo escapidu Douh!";
                        } else if ((mesh == 7 && diah >= 23) || (mesh == 8 && diah <= 22)) {
                            signo = "Leo";
                            frase = "Sin tele y sin cerveza, Homero pierde la cabeza.”";
                        } else if ((mesh == 8 && diah >= 23) || (mesh == 9 && diah <= 22)) {
                            signo = "Virgo";
                            frase = "¡Me quiero volver chango!";
                        } else if ((mesh == 9 && diah >= 23) || (mesh == 10 && diah <= 22)) {
                            signo = "Libra";
                            frase = "A la grande le puse Cuca";
                        } else if ((mesh == 10 && diah >= 23) || (mesh == 11 && diah <= 21)) {
                            signo = "Escorpión";
                            frase = "Qué elegancia la de Francia";
                        } else if ((mesh == 11 && diah >= 22) || (mesh == 12 && diah <= 21)) {
                            signo = "Sagitario";
                            frase = "¿Qué te pasó, viejo? Antes eras chévere.";
                        } else if ((mesh == 12 && diah >= 22) || (mesh == 1 && diah <= 19)) {
                            signo = "Capricornio";
                            frase = "Yo estaba en onda, pero luego cambiaron la onda...";
                        } else if ((mesh == 1 && diah >= 20) || (mesh == 2 && diah <= 18)) {
                            signo = "Acuario";
                            frase = "Sin tele y sin cerveza, Homero pierde la cabeza.";
                        } else if ((mesh == 2 && diah >= 19) || (mesh == 3 && diah <= 20)) {
                            signo = "Piscis";
                            frase = "¡Ay, esta grasa no se quita!";
                        } else {
                            signo = "Fecha inválida";
                            frase = "";
                        }

                        JOptionPane.showMessageDialog(null,
                                "Tu signo es: " + signo + "\n" + frase
                        );
                    }

                    case 9 -> {

                        int opcionesCalcular;

                        do {
                            opcionesCalcular = Integer.parseInt(
                                    JOptionPane.showInputDialog("""
                                                                1. Calcular velocidad
                                                                2. Calcular tiempo
                                                                3. Calcular distancia
                                                                4. Salir""")
                            );

                            switch (opcionesCalcular) {

                                case 1 -> {
                                    double distanciaC = Double.parseDouble(
                                            JOptionPane.showInputDialog("Ingrese distancia:")
                                    );

                                    double tiempoC = Double.parseDouble(
                                            JOptionPane.showInputDialog("Ingrese tiempo:")
                                    );

                                    if (tiempoC <= 0) {
                                        JOptionPane.showMessageDialog(null, "El tiempo debe ser mayor a 0");
                                    } else {
                                        double velocidadC = distanciaC / tiempoC;
                                        JOptionPane.showMessageDialog(null, "La velocidad es: " + velocidadC);
                                    }
                                }

                                case 2 -> {
                                    double distanciaC = Double.parseDouble(
                                            JOptionPane.showInputDialog("Ingrese distancia:")
                                    );

                                    double velocidadC = Double.parseDouble(
                                            JOptionPane.showInputDialog("Ingrese velocidad:")
                                    );

                                    if (velocidadC <= 0) {
                                        JOptionPane.showMessageDialog(null, "La velocidad debe ser mayor a 0");
                                    } else {
                                        double tiempoC = distanciaC / velocidadC;
                                        JOptionPane.showMessageDialog(null, "El tiempo es: " + tiempoC);
                                    }
                                }

                                case 3 -> {
                                    double velocidadC = Double.parseDouble(
                                            JOptionPane.showInputDialog("Ingrese velocidad:")
                                    );

                                    double tiempoC = Double.parseDouble(
                                            JOptionPane.showInputDialog("Ingrese tiempo:")
                                    );

                                    double distanciaC = velocidadC * tiempoC;
                                    JOptionPane.showMessageDialog(null, "La distancia es: " + distanciaC);
                                }

                                case 4 -> {
                                    JOptionPane.showMessageDialog(null, "Fin del menú de cálculos");
                                }

                                default -> {
                                    JOptionPane.showMessageDialog(null, "Opción inválida");
                                }
                            }

                        } while (opcionesCalcular != 4);
                    }
                    case 10 -> {

                        int numeroP;

                        do {
                            numeroP = Integer.parseInt(
                                    JOptionPane.showInputDialog("Ingrese un número:")
                            );
                        } while (numeroP < 0);

                        boolean esPrimo = true;

                        if (numeroP < 2) {
                            esPrimo = false;
                        } else if (numeroP == 2) {
                            esPrimo = true;
                        } else if (numeroP % 2 == 0) {
                            esPrimo = false;
                        } else {
                            for (int i = 3; i <= Math.sqrt(numeroP); i += 2) {
                                if (numeroP % i == 0) {
                                    esPrimo = false;
                                    break;
                                }
                            }
                        }

                        if (esPrimo) {
                            JOptionPane.showMessageDialog(null, "El número " + numeroP + " ES primo");
                        } else {
                            JOptionPane.showMessageDialog(null, "El número " + numeroP + " NO es primo");
                        }
                    }

                    case 11 -> {

                        // Pedir datos
                        String inputDia = JOptionPane.showInputDialog("Ingresa tu día de nacimiento:");
                        String inputMes = JOptionPane.showInputDialog("Ingresa tu mes de nacimiento:");
                        String inputAnio = JOptionPane.showInputDialog("Ingresa tu año de nacimiento:");

                        // Validar que no estén vacíos o cancelados
                        if (inputDia == null || inputMes == null || inputAnio == null
                                || inputDia.isEmpty() || inputMes.isEmpty() || inputAnio.isEmpty()) {

                            JOptionPane.showMessageDialog(null, "Datos inválidos");
                            break;
                        }

                        // Convertir a número (⚠️ aquí puede fallar si escriben letras)
                        int dia = Integer.parseInt(inputDia);
                        int mes = Integer.parseInt(inputMes);
                        int anio = Integer.parseInt(inputAnio);

                        // Validación básica
                        if (mes < 1 || mes > 12 || dia < 1 || dia > 31) {
                            JOptionPane.showMessageDialog(null, "Fecha inválida");
                            break;
                        }

                        // Calcular edad
                        LocalDate fechaNacimiento = LocalDate.of(anio, mes, dia);
                        LocalDate hoy = LocalDate.now();

                        int edad = Period.between(fechaNacimiento, hoy).getYears();

                        JOptionPane.showMessageDialog(null, "Tu edad es: " + edad);

                        // Clasificación
                        String clasificacion;

                        if (edad < 0) {
                            clasificacion = "Edad inválida";
                        } else if (edad <= 2) {
                            clasificacion = "Bebé";
                        } else if (edad <= 12) {
                            clasificacion = "Niño";
                        } else if (edad <= 17) {
                            clasificacion = "Adolescente";
                        } else if (edad <= 64) {
                            clasificacion = "Adulto";
                        } else {
                            clasificacion = "Adulto mayor";
                        }

                        JOptionPane.showMessageDialog(null, "Clasificación: " + clasificacion);
                    }

                    case 12 -> {

                        String inputTabla = JOptionPane.showInputDialog("Ingrese el número para la tabla:");

                        if (inputTabla == null || inputTabla.isEmpty()) {
                            JOptionPane.showMessageDialog(null, "Dato inválido");
                            break;
                        }

                        int tabla = Integer.parseInt(inputTabla);

                        if (tabla < 0) {
                            JOptionPane.showMessageDialog(null, "El número no puede ser negativo");
                            break;
                        }

                        String resultado = "Tabla del " + tabla + ":\n\n";

                        for (int i = 0; i <= 10; i++) {
                            resultado += tabla + " x " + i + " = " + (tabla * i) + "\n";
                        }

                        JOptionPane.showMessageDialog(null, resultado);
                    }
                    case 13 -> {

                        String inputRadio = JOptionPane.showInputDialog("Ingrese el radio del círculo:");

                        // Validar cancelación o vacío
                        if (inputRadio == null || inputRadio.isEmpty()) {
                            JOptionPane.showMessageDialog(null, "Dato inválido");
                            break;
                        }

                        double radioPana = Double.parseDouble(inputRadio);

                        if (radioPana <= 0) {
                            JOptionPane.showMessageDialog(null, "El radio debe ser mayor a cero");
                            break;
                        }

                        double areaCirculo = Math.PI * radioPana * radioPana;

                        JOptionPane.showMessageDialog(null,
                                "El área del círculo es: " + areaCirculo);
                    }

                    case 14 -> {

                        int menuCuadrilatero;

                        do {

                            String opcion = JOptionPane.showInputDialog("""
                1. Cuadrado
                2. Rectángulo
                3. Trapecio
                4. Rombo
                5. Salir
                """);

                            // Validar cancelación o vacío
                            if (opcion == null || opcion.isEmpty()) {
                                JOptionPane.showMessageDialog(null, "Dato inválido");
                                break;
                            }

                            menuCuadrilatero = Integer.parseInt(opcion);

                            switch (menuCuadrilatero) {

                                case 1 -> {
                                    String inputLado = JOptionPane.showInputDialog("Lado:");
                                    if (inputLado == null || inputLado.isEmpty()) {
                                        break;
                                    }

                                    double ladoCua = Double.parseDouble(inputLado);

                                    JOptionPane.showMessageDialog(null,
                                            "Área: " + (ladoCua * ladoCua));
                                }

                                case 2 -> {
                                    String inputBase = JOptionPane.showInputDialog("Base:");
                                    String inputAltura = JOptionPane.showInputDialog("Altura:");

                                    if (inputBase == null || inputAltura == null
                                            || inputBase.isEmpty() || inputAltura.isEmpty()) {
                                        break;
                                    }

                                    double baseCua = Double.parseDouble(inputBase);
                                    double alturaCua = Double.parseDouble(inputAltura);

                                    JOptionPane.showMessageDialog(null,
                                            "Área: " + (baseCua * alturaCua));
                                }

                                case 3 -> {
                                    String inputMayor = JOptionPane.showInputDialog("Base mayor:");
                                    String inputMenor = JOptionPane.showInputDialog("Base menor:");
                                    String inputAltura = JOptionPane.showInputDialog("Altura:");

                                    if (inputMayor == null || inputMenor == null || inputAltura == null
                                            || inputMayor.isEmpty() || inputMenor.isEmpty() || inputAltura.isEmpty()) {
                                        break;
                                    }

                                    double baseMayor = Double.parseDouble(inputMayor);
                                    double baseMenor = Double.parseDouble(inputMenor);
                                    double altura = Double.parseDouble(inputAltura);

                                    double area = ((baseMayor + baseMenor) / 2) * altura;

                                    JOptionPane.showMessageDialog(null,
                                            "Área: " + area);
                                }

                                case 4 -> {
                                    String inputMayor = JOptionPane.showInputDialog("Diagonal mayor:");
                                    String inputMenor = JOptionPane.showInputDialog("Diagonal menor:");

                                    if (inputMayor == null || inputMenor == null
                                            || inputMayor.isEmpty() || inputMenor.isEmpty()) {
                                        break;
                                    }

                                    double dMayor = Double.parseDouble(inputMayor);
                                    double dMenor = Double.parseDouble(inputMenor);

                                    JOptionPane.showMessageDialog(null,
                                            "Área: " + ((dMayor * dMenor) / 2));
                                }

                                case 5 -> {
                                    JOptionPane.showMessageDialog(null, "Gracias");
                                }

                                default -> {
                                    JOptionPane.showMessageDialog(null, "Opción no válida");
                                }
                            }

                        } while (menuCuadrilatero != 5);
                    }

                    case 15 -> {

                        String inputRadio = JOptionPane.showInputDialog("Ingrese el radio de la esfera:");

                        // Validar cancelación o vacío
                        if (inputRadio == null || inputRadio.isEmpty()) {
                            JOptionPane.showMessageDialog(null, "Dato inválido");
                            break;
                        }

                        double esferaRadio = Double.parseDouble(inputRadio);

                        if (esferaRadio <= 0) {
                            JOptionPane.showMessageDialog(null, "El radio debe ser mayor a 0");
                            break;
                        }

                        double esferaVolumen = (4.0 / 3.0) * Math.PI * Math.pow(esferaRadio, 3);

                        JOptionPane.showMessageDialog(null,
                                "El volumen de la esfera es: " + esferaVolumen);
                    }

                    case 16 -> {

                        double PiramideLado = Double.parseDouble(JOptionPane.showInputDialog("lado base"));

                        double PiramideAltura = Double.parseDouble(JOptionPane.showInputDialog("Lado altura"));

                        double PiramideVolumen = (1.0 / 3.0) * (PiramideLado * PiramideAltura);
                        JOptionPane.showMessageDialog(null,
                                "El volumen de la pirámide es: " + String.format("%.2f", PiramideVolumen));
                    }

                    case 17 -> {
                        long num = Long.parseLong(
                                JOptionPane.showInputDialog("Ingrese un número:")
                        );

                        if (esCapicua(num)) {
                            JOptionPane.showMessageDialog(null, "Es capicúa");
                        } else {
                            JOptionPane.showMessageDialog(null, "No es capicúa");
                        }
                    }

                    case 18 -> {
                        double Cateto1 = Double.parseDouble(
                                JOptionPane.showInputDialog("Cateto 1:")
                        );

                        double Cateto2 = Double.parseDouble(
                                JOptionPane.showInputDialog("Cateto 2:")
                        );

                        double Hipotenusa = Math.sqrt(Math.pow(Cateto1, 2) + Math.pow(Cateto2, 2));

                        JOptionPane.showMessageDialog(null,
                                "La hipotenusa es: " + String.format("%.2f", Hipotenusa));
                    }

                    case 19 -> {
                        JOptionPane.showMessageDialog(null, "Gracias...");
                    }

                    default -> {
                        JOptionPane.showMessageDialog(null, "Opción en construcción");
                    }
                }

            } catch (HeadlessException | NumberFormatException e) {
                JOptionPane.showMessageDialog(null, "Error, ingrese un número válido");
                mennu = 0;
            }

        } while (mennu != 19);
    }
}
