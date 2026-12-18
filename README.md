## React + Web Services + API IBGE

Projeto da disciplina de Desenvolvimento Web (IFMG Ibirité). 
Consome o web service de localidades do IBGE em um componente React e lista os estados brasileiros.

🔗 Link:https://api-js-react.netlify.app/

O que faz: Busca os estados na API do IBGE, guarda o resultado no estado e renderiza a lista com nome e sigla.

## API utilizada

```
GET https://servicodados.ibge.gov.br/api/v1/localidades/estados?orderBy=nome
```

Documentação: [API de Localidades do IBGE](https://servicodados.ibge.gov.br/api/docs/localidades)

## Tecnologias

- React 18 (via CDN)
- JSX com Babel Standalone
- Hooks `useState` e `useEffect`
