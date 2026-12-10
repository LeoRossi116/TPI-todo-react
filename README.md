# To-Do List in React

Applicazione To-Do List realizzata con **React** e **Vite** a partire dal Laboratorio 10.1 della dispensa di TPSIT (Settimana 8 — `useState`).

## Funzionalità

- Aggiunta di nuovi task tramite form e input controllato (senza task vuoti).
- Completamento di un task cliccando sul suo titolo.
- Modifica rapida del titolo di un task (`✎`), con salvataggio su `Invio` o perdita del focus (`onBlur`).
- Eliminazione di un task (`×`).
- Contatore dei task totali e completati.
- Salvataggio automatico su `localStorage` (chiave `todo-tasks`).

## Struttura del progetto (`src/`)

```text
src/
├── components/
│   ├── TodoInput.jsx
│   ├── TodoItem.jsx
│   └── TodoList.jsx
├── App.jsx
├── index.css
└── main.jsx
