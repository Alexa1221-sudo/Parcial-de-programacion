# Parcial-de-programacion

// Clase base Libro
public class Libro {
    private String titulo;
    private String autor;
    private int numEjemplares;
    private int numPrestados;

    // Constructor por defecto
    public Libro() {}

    // Constructor con parámetros
    public Libro(String titulo, String autor, int numEjemplares, int numPrestados) {
        this.titulo = titulo;
        this.autor = autor;
        this.numEjemplares = numEjemplares;
        this.numPrestados = numPrestados;
    }

    // Getters y Setters
    public String getTitulo() { return titulo; }
    public void setTitulo(String titulo) { this.titulo = titulo; }

    public String getAutor() { return autor; }
    public void setAutor(String autor) { this.autor = autor; }

    public int getNumEjemplares() { return numEjemplares; }
    public void setNumEjemplares(int numEjemplares) { this.numEjemplares = numEjemplares; }

    public int getNumPrestados() { return numPrestados; }
    public void setNumPrestados(int numPrestados) { this.numPrestados = numPrestados; }

    // Método préstamo
    public boolean prestar() {
        if (numPrestados < numEjemplares) {
            numPrestados++;
            return true;
        }
        return false;
    }

    // Método devolución
    public boolean devolver() {
        if (numPrestados > 0) {
            numPrestados--;
            return true;
        }
        return false;
    }

    @Override
    public String toString() {
        return "Libro: " + titulo + " | Autor: " + autor +
               " | Ejemplares: " + numEjemplares +
               " | Prestados: " + numPrestados;
    }
}

// Subclase LibroTexto
class LibroTexto extends Libro {
    private String curso;

    public LibroTexto(String titulo, String autor, int numEjemplares, int numPrestados, String curso) {
        super(titulo, autor, numEjemplares, numPrestados);
        this.curso = curso;
    }

    @Override
    public String toString() {
        return super.toString() + " | Curso: " + curso;
    }
}

// Subclase LibroTextoUNIAC
class LibroTextoUNIAC extends LibroTexto {
    private String facultad;

    public LibroTextoUNIAC(String titulo, String autor, int numEjemplares, int numPrestados, String curso, String facultad) {
        super(titulo, autor, numEjemplares, numPrestados, curso);
        this.facultad = facultad;
    }

    @Override
    public String toString() {
        return super.toString() + " | Facultad: " + facultad;
    }
}

// Subclase Novela
class Novela extends Libro {
    private String tipo;

    public Novela(String titulo, String autor, int numEjemplares, int numPrestados, String tipo) {
        super(titulo, autor, numEjemplares, numPrestados);
        this.tipo = tipo;
    }

    @Override
    public String toString() {
        return super.toString() + " | Tipo: " + tipo;
    }
}

// Clase Main para pruebas
public class Main {
    public static void main(String[] args) {
        // Objeto libro1 con parámetros
        Libro libro1 = new Libro("Cien años de soledad", "Gabriel García Márquez", 5, 2);

        // Objeto libro2 con constructor por defecto
        Libro libro2 = new Libro();
        libro2.setTitulo("El Quijote");
        libro2.setAutor("Miguel de Cervantes");
        libro2.setNumEjemplares(3);
        libro2.setNumPrestados(1);

        // Objeto LibroTextoUNIAC
        LibroTextoUNIAC textoUniac = new LibroTextoUNIAC("Matemáticas Avanzadas", "Juan Pérez", 10, 3, "Ingeniería", "Facultad de Ciencias");

        // Objeto Novela
        Novela novela = new Novela("La sombra del viento", "Carlos Ruiz Zafón", 7, 0, "Histórica");

        // Pruebas de préstamo y devolución
        System.out.println(libro1.prestar()); // true
        System.out.println(libro1.devolver()); // true

        // Mostrar objetos
        System.out.println(libro1);
        System.out.println(libro2);
        System.out.println(textoUniac);
        System.out.println(novela);
    }
}
