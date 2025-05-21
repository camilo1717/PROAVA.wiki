```Java
package ec.edu.utpl.carreras.computacion.proava.clases.s1;

import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) throws IOException, InterruptedException {
        List<String> urls = Procesos.readUrls("C:/Users/USUARIO/Downloads/urls_parcial1-1.txt");
        List<Thread> hilos = new ArrayList<>();
        List<ProcesadorURL> procesadores = new ArrayList<>();

        for (String url : urls) {
            ProcesadorURL p = new ProcesadorURL(url);
            Thread hilo = Thread.startVirtualThread(p);
            hilos.add(hilo);
            procesadores.add(p);
        }

        for (Thread t : hilos) {
            t.join();
        }

        Procesos.writeResults("resultados.csv", procesadores);
        System.out.println("Proceso realizado con exito");
        System.out.println("El archivo resultados.csv se ha generado correctamente.");
    }
}
```

```Java
package ec.edu.utpl.carreras.computacion.proava.clases.s1;

import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.net.URI;
import java.net.URL;
import java.util.HashSet;
import java.util.Set;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class ProcesadorURL implements Runnable {
    private final String url;
    private int cantidadEnlaces;

    public ProcesadorURL(String url) {
        this.url = url;
    }

    @Override
    public void run() {
        int cantidad = 0;

        try {
            URL urlObj = new URL(url);
            BufferedReader reader = new BufferedReader(new InputStreamReader(urlObj.openStream()));
            StringBuilder html = new StringBuilder();
            String linea;

            while ((linea = reader.readLine()) != null) {
                html.append(linea);
            }
            reader.close();

            String dominio = Procesos.getDomainName(url);
            Set<String> internos = new HashSet<>();

            Pattern pattern = Pattern.compile("href=[\"']([^\"'#]+)[\"']");
            Matcher matcher = pattern.matcher(html.toString());

            while (matcher.find()) {
                String encontrado = matcher.group(1);
                if (encontrado.startsWith("/")) {
                    internos.add(encontrado); // relativo
                } else {
                    try {
                        URI encontradoUri = new URI(encontrado);
                        String host = encontradoUri.getHost();
                        if (host != null && host.contains(dominio)) {
                            internos.add(encontrado);
                        }
                    } catch (Exception ignored) {}
                }
            }

            cantidad = internos.size();
        } catch (Exception e) {
            cantidad = -1;
        }

        this.cantidadEnlaces = cantidad;
    }

    public String getUrl() {
        return url;
    }

    public int getCantidadEnlaces() {
        return cantidadEnlaces;
    }
}
```

```Java
package ec.edu.utpl.carreras.computacion.proava.clases.s1;

import java.io.IOException;
import java.io.PrintWriter;
import java.net.URI;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.*;

public class Procesos {

    public static List<String> readUrls(String path) throws IOException {
        return new ArrayList<>(new HashSet<>(Files.readAllLines(Paths.get(path))));
    }

    public static void writeResults(String path, List<ProcesadorURL> procesadores) throws IOException {
        try (PrintWriter writer = new PrintWriter(path)) {
            writer.println("URL,CantidadInternas");
            for (ProcesadorURL p : procesadores) {
                writer.printf("%s,%d%n", p.getUrl(), p.getCantidadEnlaces());
            }
        }
    }

    public static String getDomainName(String url) {
        try {
            URI uri = new URI(url);
            String dominio = uri.getHost();
            return dominio != null ? dominio.replace("www.", "") : "";
        } catch (Exception e) {
            return "";
        }
    }
}
```