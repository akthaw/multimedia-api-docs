# Quickstart Guide: How to Get Pokémon Data from the PokéAPI

This guide will walk you through making a simple API call to retrieve data for a specific Pokémon. We'll use **Postman** to get information about the Pokémon "ditto".

<br>

<iframe width="560" height="315" src="https://www.youtube.com/embed/tgRCpWr8DSg?si=xDVSA5yNk19eOlwk" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---

## **Endpoint: Get Pokémon by Name or ID**

This endpoint retrieves a full data resource for a single Pokémon.

### **HTTP Request**
`GET https://pokeapi.co/api/v2/pokemon/{id_or_name}`

### **Path Parameters**

| Parameter | Type   | Description |
| :--- | :--- | :--- |
| `id_or_name` | string | **Required.** The ID (e.g., 132) or name (e.g., "ditto") of the Pokémon. |

### **Sample Request (Postman)**

1.  Open Postman and set the request type to **GET**.
2.  Enter the Request URL: `https://pokeapi.co/api/v2/pokemon/ditto`
3.  Click **Send**.

### **Sample Response (Trimmed)**

A successful request will return a `200 OK` status and a JSON body. Below are some of the key fields from the response.

```json
{
  "id": 132,
  "name": "ditto",
  "height": 3,
  "weight": 40,
  "sprites": {
    "front_default": "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/132.png",
    "other": {
      "official-artwork": {
        "front_default": "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/132.png"
      }
    }
  },
  "types": [
    {
      "slot": 1,
      "type": {
        "name": "normal",
        "url": "https://pokeapi.co/api/v2/type/1/"
      }
    }
  ]
}
