# Projet Retell AI — Sofia (Plomberie Martin)

## Contexte
Agent vocal IA de démo pour une entreprise de plomberie fictive, créé via l'API REST Retell AI.

## Credentials & IDs

| Ressource           | Valeur                                  |
|---------------------|-----------------------------------------|
| API Key             | voir `.env` — variable `RETELL_API_KEY` |
| Conversation Flow   | `conversation_flow_c50d565d9d6b`        |
| Agent ID            | `agent_53f97f977eb4037e9d976ccf41`      |
| Voice               | `minimax-Camille` (française, féminine) |
| Language            | `fr-FR`                                 |
| Modèle LLM          | `gpt-4.1` (cascading)                   |

## Dashboard
https://dashboard.retellai.com

## Agent : Sofia

**Nom** : Sofia — Réceptionniste de Plomberie Martin & Fils  
**Entreprise fictive** : Plomberie Martin & Fils, Paris + petite couronne (75, 92, 93, 94)  
**Personnalité** : Chaleureuse, professionnelle, vouvoiement systématique, réponses courtes (2-3 phrases max)

## Architecture du Conversation Flow

### Nœud de départ
- **`accueil`** (`static_text`) → `"Plomberie Martin, j'écoute ?"`
  - → `urgence` : si fuite active / inondation / coupure d'eau
  - → `qualification` : si problème (fuite, panne, bouchon...) OU projet de travaux (rénovation, installation, remplacement)
  - → `information` : si question générale (tarifs, horaires, services)

### Flow Urgence
```
urgence (prompt) → fin_urgence (static_text) → end
```
- Collecte adresse + numéro de rappel
- Promet un rappel technicien dans 10 min

### Flow Rendez-vous
```
qualification (prompt)
  → consultation_agenda (static_text, simule recherche)
    → proposition_creneau (static_text, "demain 10h30 avec Julien")
      → confirmation_rdv (prompt)  ← si accepté
        → reponse_question (prompt) → cloture → end
        → cloture → end
      → autre_creneau (prompt)     ← si refusé
        → confirmation_rdv         ← si 2e créneau accepté
        → prise_rappel (prompt)    ← si aucun créneau ne convient
          → fin_rappel (static_text) → end
```

### Flow Information
```
information (prompt)
  → qualification  ← si le client veut un RDV
  → cloture        ← si fin de conversation
```

### Flow Réponse aux questions (post-confirmation)
```
reponse_question (prompt) → cloture → end
```
- Répond prix/durée honnêtement
- Reste dans le nœud tant que le client pose des questions (géré par le LLM)

## Corrections apportées lors de la création

| Problème | Correction |
|----------|-----------|
| `instruction.type: "static_sentence"` invalide | → `"static_text"` |
| `type: "end_call"` invalide pour nœud end | → `"end"` |
| `conversation_flow_id` en top-level dans create-agent | → imbriqué dans `response_engine: { type, version, conversation_flow_id }` |
| Champs manquants dans create-conversation-flow | → ajout `start_speaker: "agent"` et `model_choice` |
| Self-loops interdits (`reponse_question → reponse_question`, `information → information`) | → suppression des edges auto-référencés |

## Modification manuelle post-création
- Message d'accueil simplifié : `"Plomberie Martin, j'écoute ?"` (au lieu de la phrase complète de présentation)

## API Retell — Endpoints utilisés

```bash
# Lister les agents
GET  https://api.retellai.com/list-agents

# Lister les voix
GET  https://api.retellai.com/list-voices

# Lister les flows
GET  https://api.retellai.com/list-conversation-flows

# Créer un flow
POST https://api.retellai.com/create-conversation-flow

# Mettre à jour un flow
PATCH https://api.retellai.com/update-conversation-flow/{id}

# Lire un flow
GET  https://api.retellai.com/get-conversation-flow/{id}

# Créer un agent
POST https://api.retellai.com/create-agent

# Lire un agent
GET  https://api.retellai.com/get-agent/{id}
```

Header requis sur tous les appels :
```
Authorization: Bearer key_7e046dd41d8e8e5503522cc60811
Content-Type: application/json
```

## Structure d'un nœud conversation (référence)

```json
{
  "id": "nom_noeud",
  "type": "conversation",
  "instruction": {
    "type": "static_text",   // ou "prompt"
    "text": "Texte fixe lu par l'agent"
  },
  "edges": [
    {
      "id": "edge_unique_id",
      "transition_condition": {
        "type": "prompt",
        "prompt": "Condition en langage naturel"
      },
      "destination_node_id": "noeud_destination"
    }
  ]
}
```

**Règles importantes :**
- `static_text` → phrase fixe lue mot pour mot
- `prompt` → le LLM génère la réponse selon l'instruction
- Les self-loops (nœud pointant vers lui-même) sont **interdits** par l'API
- Le nœud `end` est de type `"end"` (pas `"end_call"`)

## Scénarios de test recommandés

1. **Flow RDV** : "Bonjour, j'ai une fuite sous mon évier"
2. **Flow urgence** : "Bonjour, c'est urgent, il y a de l'eau partout !"
3. **Flow information** : "Bonjour, quels sont vos tarifs ?"

Test via : Dashboard → Agent → bouton "Test" → "Web Call"

## Fichiers locaux

| Fichier | Description |
|---------|-------------|
| `/tmp/retell_flow_payload.json` | Payload JSON du conversation flow (état courant) |
| `/tmp/retell_agent.json` | Réponse API de création de l'agent |
| `/tmp/retell_flow_current.json` | Dernier état du flow récupéré depuis l'API |
