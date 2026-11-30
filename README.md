# EduFácil – Línea de Productos de Software

Línea de productos de software (LPS) para plataformas educativas. A partir de una plataforma base común se derivan cuatro productos: **Colegio**, **Academia**, **Universidad** y **Empresa**.

Trabajo en grupo de la materia **Fábrica de Software** (unidad *Líneas de Productos de Software*), Universidad Técnica del Norte – Carrera de Software.

- **Docente:** PhD. Antonio Quiña-Mera
- **Integrantes:** Fierro Luis, Mejia Dennis, Oyagata Alexis

## Portafolio de productos

| Producto | Mercado objetivo | Features variables activas |
|---|---|---|
| EduFácil Colegio | Colegios pequeños y medianos | Servidor propio, autenticación local, reportes básicos, foros, gamificación |
| EduFácil Academia | Academias de cursos online | Nube, Google, pagos con tarjeta, reportes avanzados, certificados |
| EduFácil Universidad | Universidades e institutos | Nube, local + Google, videoclases, reportes avanzados, foros |
| EduFácil Empresa | Capacitación interna | Nube, Google, videoclases, reportes avanzados, certificados |

Los cuatro comparten el núcleo: usuarios, cursos, contenido, evaluaciones, calificaciones, notificaciones, autenticación y despliegue.

## Feature Model (FODA)

![Feature Model de EduFácil](feature-model/feature_model_FODA.png)

- **23 features**: raíz, 8 obligatorias, 6 opcionales y 8 subfeatures en grupos OR / XOR.
- **5 cross-tree constraints:**

| ID | Regla | Motivo |
|---|---|---|
| C1 | Videoclases ⇒ Nube | El video en vivo necesita un servicio externo y ancho de banda |
| C2 | ServidorPropio ⇒ ¬Pagos | Una instalación local no vende cursos ni expone una pasarela de pagos |
| C3 | Gamificacion ⇒ Reportes | Puntos y rankings se calculan con los datos de reportes |
| C4 | Certificados ⇒ Reportes | El certificado se emite con el registro consolidado del estudiante |
| C5 | Avanzados ⇒ Nube | La analítica avanzada requiere procesamiento en la nube |

- **354 configuraciones válidas** y ningún feature muerto.

## Estructura del repositorio

```
architecture/                    Diagramas C4 (nivel 1: contexto, nivel 2: contenedores)
configs/                         Configuraciones de los 4 productos (formato .config de FeatureIDE)
feature-model/                   model.xml (FeatureIDE) y el diagrama FODA en PNG
Trabajo en grupos_informe.pdf    Informe del trabajo
```

## Cómo abrirlo en FeatureIDE

1. En Eclipse con FeatureIDE: **File → New → Other… → FeatureIDE → FeatureIDE Project**.
2. Copia `feature-model/model.xml` a la raíz del proyecto (reemplaza el existente).
3. Copia los archivos de `configs/` a la carpeta `configs` del proyecto y presiona **F5**.
4. Abre cada `.config`, pestaña **Configuration**: las cuatro deben aparecer como *valid*.
5. **Window → Show View → FeatureIDE Statistics** muestra el número de features y de configuraciones (354).

## Arquitectura de referencia

Monolito modular web: aplicación web (React), API backend (Node.js) con los módulos del núcleo y un módulo por variation point. El **Configurador** lee el `.config` del producto y decide qué módulos se incluyen y qué feature flags se encienden.

| Variation point | Mecanismo | Binding time |
|---|---|---|
| Autenticación | Strategy (`IAuthProvider`) | Load-time |
| Despliegue | Perfiles de build (docker-compose) | Deploy-time |
| Pagos | Strategy + inyección de dependencias | Runtime |
| Videoclases | Inyección de dependencias (`IVideoProvider`) | Deploy-time |
| Reportes | Strategy (`IReportStrategy`) | Load-time |
| Foros | Feature flag | Load-time |
| Gamificación | Feature flag + Observer | Load-time |
| Certificados | Plugin (`ICertificateGenerator`) | Load-time |

## Análisis económico

Con el modelo de Clements & Northrop, la plataforma base cuesta USD 104 000 y cada producto, USD 12 480 con LPS frente a USD 58 240 desarrollado ad-hoc. El **break-even** es de 2,27 productos, es decir, **3 productos**. Con los 4 del portafolio el ahorro es de USD 79 040 (ROI del 76 %).
