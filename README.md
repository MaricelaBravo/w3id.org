# nutri-diabetes-mx

Red de ontologías para asistir a nutricionistas en la generación de recomendaciones de planes alimenticios personalizados para pacientes con diabetes, basada en el Sistema Mexicano de Alimentos Equivalentes (SMAE) y la NOM-015-SSA2-2010.

*An ontology network to support nutritionists in building personalized meal plans for patients with diabetes, based on the Mexican System of Food Equivalents (SMAE) and the Mexican standard NOM-015-SSA2-2010.*

Versión 1.0 (diciembre 2026). Universidad Autónoma Metropolitana, Unidad Azcapotzalco.

## Ontologías

| Ontología | IRI | Archivo | Contenido |
| --- | --- | --- | --- |
| Alimento | https://w3id.org/nutri-diabetes-mx/alimento | [alimento.owl](alimento.owl) | Grupos y subgrupos del SMAE definidos por su aporte por equivalente (19 clases definidas), nutrimentos y 97 alimentos |
| Persona | https://w3id.org/nutri-diabetes-mx/persona | [persona.owl](persona.owl) | Datos del paciente, etapas de vida, enfermedades y estados de glucemia en ayuno |
| Plan alimenticio | https://w3id.org/nutri-diabetes-mx/plan | [plan.owl](plan.owl) | Planes alimenticios, platillos y número de equivalentes por grupo; importa Persona y Alimento |

Formato: OWL 2 DL, serialización OWL/XML. Las clases y propiedades tienen etiquetas en español e inglés, y anotaciones SKOS hacia la Human Disease Ontology (DOID) y FoodOn.

## Uso

Abra `plan.owl` en [Protégé](https://protege.stanford.edu/); el archivo `catalog-v001.xml` resuelve las importaciones a los archivos locales. La red es consistente con el razonador HermiT.

Los umbrales de glucemia (NOM-015-SSA2-2010) y la tipificación de algunos alimentos de ejemplo son provisionales y están en revisión con una nutrióloga.

## Autoría

- Alejandra Valencia Riou
- Maricela Claudia Bravo Contreras
- Regina Motz

## Licencia

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Ver [LICENSE](LICENSE).
