# critical-critical.py

"""
IA ORIGEN — Evaluación crítica
Versión: 0.1 ALFA
"""

class OrigenCritical:

    def evaluar_informacion(self, afirmacion, evidencias):
        if not isinstance(afirmacion, str) or not afirmacion.strip():
            raise ValueError("La afirmación no puede estar vacía.")

        if not isinstance(evidencias, list):
            raise TypeError("Las evidencias deben estar en una lista.")

        if not evidencias:
            return {
                "afirmacion": afirmacion,
                "clasificacion": "sin_evidencia",
                "conclusion": "No hay evidencias suficientes para aceptar esta afirmación."
            }

        verificadas = [
            evidencia for evidencia in evidencias
            if isinstance(evidencia, dict)
            and evidencia.get("verificada") is True
        ]

        if not verificadas:
            clasificacion = "pendiente_de_verificacion"
            conclusion = "Las evidencias todavía necesitan verificarse."
        else:
            clasificacion = "con_evidencia"
            conclusion = "Existen evidencias marcadas como verificadas. Se requiere evaluar su calidad e independencia."

        return {
            "afirmacion": afirmacion,
            "clasificacion": clasificacion,
            "evidencias_verificadas": len(verificadas),
            "conclusion": conclusion
        }

    def comparar_hipotesis(self, hipotesis_a, hipotesis_b):
        return {
            "hipotesis_a": hipotesis_a,
            "hipotesis_b": hipotesis_b,
            "estado": "pendiente_de_comparacion",
            "mensaje": "Ambas hipótesis deben contrastarse con evidencias."
        }
