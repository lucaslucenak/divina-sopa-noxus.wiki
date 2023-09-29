{
	"info": {
		"_postman_id": "6f8804de-b788-4c5d-9783-cd1e461b64e5",
		"name": "Divina Sopa",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "17375196"
	},
	"item": [
		{
			"name": "Noxus",
			"item": [
				{
					"name": "Order",
					"item": [
						{
							"name": "Order",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"observation\": \"sem torrada\",\r\n    \"dispatchTime\": \"2023-07-27T15:30:00\",\r\n    \"arrivalForecast\": \"2023-07-27T16:15:00\",\r\n    \"addressId\": 1,\r\n    \"clientAccountId\": 2,\r\n    \"paymentMethodId\": 1,\r\n    \"deliveryTypeId\": 1,\r\n    \"soupsIds\": {\r\n        \"1\": 10\r\n    },\r\n    \"drinksIds\": {\r\n        \"1\": 2\r\n    }\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/order",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"order"
									]
								}
							},
							"response": []
						},
						{
							"name": "Order",
							"request": {
								"method": "PUT",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"id\": 2,\r\n    \"observation\": \"sem torradaaaaaaaaaaaa\",\r\n    \"dispatchTime\": \"2023-07-27T15:30:00\",\r\n    \"arrivalForecast\": \"2023-07-27T16:15:00\",\r\n    \"addressId\": 1,\r\n    \"clientAccountId\": 1,\r\n    \"paymentMethodId\": 1,\r\n    \"deliveryTypeId\": 1,\r\n    \"soupsIds\": {\r\n        \"1\": 100\r\n    },\r\n    \"drinksIds\": {\r\n        \"1\": 200\r\n    }\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/order/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"order",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "Order By Id",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/order/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"order",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "All Orders",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/order",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"order"
									]
								}
							},
							"response": []
						},
						{
							"name": "Order By Id",
							"request": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/order/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"order",
										"2"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "Address",
					"item": [
						{
							"name": "Addresses",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/address",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"address"
									]
								}
							},
							"response": []
						},
						{
							"name": "Address by Id",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/address/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"address",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "Address",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"streetName\": \"Rua aleatoria\",\r\n    \"houseNumber\": \"1213A\",\r\n    \"city\": \"Campina Grande\",\r\n    \"cep\": \"12345-678\",\r\n    \"referencePoint\": \"Rua ao lado do posto maia\",\r\n    \"neighbourhoodId\": 1,\r\n    \"clientAccountId\": 1\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/address",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"address"
									]
								}
							},
							"response": []
						},
						{
							"name": "Address By Id",
							"request": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/address/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"address",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "Address",
							"request": {
								"method": "PUT",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"id\": 2,\r\n    \"streetName\": \"Rua aleatoria att\",\r\n    \"houseNumber\": \"1213A\",\r\n    \"city\": \"Campina Grande att\",\r\n    \"cep\": \"12345-678\",\r\n    \"referencePoint\": \"Rua ao lado do posto maia\",\r\n    \"neighbourhoodId\": 1,\r\n    \"clientAccountId\": 1\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/address/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"address",
										"2"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "Client Account",
					"item": [
						{
							"name": "Client Account By Id",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/client-account/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"client-account",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "Client Accounts",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/client-account",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"client-account"
									]
								}
							},
							"response": []
						},
						{
							"name": "Client Account",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"firstName\": \"Jose arroz\",\r\n    \"lastName\": \"e feijão\",\r\n    \"cpf\": \"108.917.264-89\",\r\n    \"email\": \"lucas.lucenak@gmail.com\",\r\n    \"statusId\": 1\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/client-account",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"client-account"
									]
								}
							},
							"response": []
						},
						{
							"name": "Client Account",
							"request": {
								"method": "PUT",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"id\": 2,\r\n    \"firstName\": \"Jose arroz atualizado\",\r\n    \"lastName\": \"e feijão\",\r\n    \"cpf\": \"108.917.264-89\",\r\n    \"email\": \"lucas.lucenakaa@gmail.com\",\r\n    \"statusId\": 1\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/client-account/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"client-account",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "Client Account",
							"request": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/client-account/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"client-account",
										"2"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "Drink",
					"item": [
						{
							"name": "Drinks",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/drink",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"drink"
									]
								}
							},
							"response": []
						},
						{
							"name": "Drink By Id",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/drink/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"drink",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "Drink",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"name\": \"Fanta Laranja 1L\",\r\n    \"price\": 7.5\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/drink",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"drink"
									]
								}
							},
							"response": []
						},
						{
							"name": "Drink",
							"request": {
								"method": "PUT",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"id\": \"2\",\r\n    \"name\": \"Fanta Laranja 1L\",\r\n    \"price\": 200.80\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/drink/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"drink",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "New Request",
							"request": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/drink/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"drink",
										"2"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "Neighbourhood",
					"item": [
						{
							"name": "Neighbourhoods",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/neighbourhood",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"neighbourhood"
									]
								}
							},
							"response": []
						},
						{
							"name": "Neighbourhood By Id",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/neighbourhood/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"neighbourhood",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "Neighbourhood",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"neighbourhood\": \"Catolé\",\r\n    \"deliveryTax\": 7.0\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/neighbourhood",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"neighbourhood"
									]
								}
							},
							"response": []
						},
						{
							"name": "Neighbourhood",
							"request": {
								"method": "PUT",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"id\": 2,\r\n    \"neighbourhood\": \"Catolé\",\r\n    \"deliveryTax\": 700.0\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/neighbourhood/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"neighbourhood",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "Neighbourhood",
							"request": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/neighbourhood/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"neighbourhood",
										"2"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "Size",
					"item": [
						{
							"name": "Sizes",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/size",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"size"
									]
								}
							},
							"response": []
						},
						{
							"name": "Size By Id",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/size/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"size",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "Size",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"size\": \"size teste\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/size",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"size"
									]
								}
							},
							"response": []
						},
						{
							"name": "Size",
							"request": {
								"method": "PUT",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"id\": 2,\r\n    \"size\": \"size teste att\"\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/size/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"size",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "Size",
							"request": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/size/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"size",
										"2"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "Soup",
					"item": [
						{
							"name": "Soups",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/soup",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"soup"
									]
								}
							},
							"response": []
						},
						{
							"name": "Soup By Id",
							"request": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/soup/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"soup",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "Soup",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"name\": \"FRANGO\",\r\n    \"price\": 16.0,\r\n    \"sizeId\": 1\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/soup",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"soup"
									]
								}
							},
							"response": []
						},
						{
							"name": "Soup",
							"request": {
								"method": "PUT",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "{\r\n    \"id\": 2,\r\n    \"name\": \"FRANGOoooooooooo\",\r\n    \"price\": 16.0,\r\n    \"sizeId\": 1\r\n}",
									"options": {
										"raw": {
											"language": "json"
										}
									}
								},
								"url": {
									"raw": "http://localhost:8080/soup/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"soup",
										"2"
									]
								}
							},
							"response": []
						},
						{
							"name": "Soup",
							"request": {
								"method": "DELETE",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/soup/2",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"soup",
										"2"
									]
								}
							},
							"response": []
						}
					]
				}
			]
		},
		{
			"name": "Demacia",
			"item": [
				{
					"name": "Address",
					"item": [
						{
							"name": "Address In Queue",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "asdasdasd"
								},
								"url": {
									"raw": "http://localhost:8080/address-request/save-address",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"address-request",
										"save-address"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "Client Account",
					"item": [
						{
							"name": "Client Account In Queue",
							"request": {
								"method": "POST",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/client-account-request/save-address",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"client-account-request",
										"save-address"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "Drink",
					"item": [
						{
							"name": "Drink In Queue",
							"request": {
								"method": "POST",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/drink-request/save-drink",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"drink-request",
										"save-drink"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "Neighbourhood",
					"item": [
						{
							"name": "Neighbourhood In Queue",
							"request": {
								"method": "POST",
								"header": [],
								"url": {
									"raw": "http://localhost:8080/neighbourhood-request/save-neighbourhood",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"neighbourhood-request",
										"save-neighbourhood"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "Order",
					"item": [
						{
							"name": "Order In Queue",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "testeeeasdasdasdasdasdasdasd"
								},
								"url": {
									"raw": "http://localhost:8080/order-request/save-order",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"order-request",
										"save-order"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "Size",
					"item": [
						{
							"name": "Size In Queue",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "testeeeasdasdasdasdasdasdasd"
								},
								"url": {
									"raw": "http://localhost:8080/size-request/save-size",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"size-request",
										"save-size"
									]
								}
							},
							"response": []
						}
					]
				},
				{
					"name": "Soup",
					"item": [
						{
							"name": "Soup In Queue",
							"request": {
								"method": "POST",
								"header": [],
								"body": {
									"mode": "raw",
									"raw": "testeeeasdasdasdasdasdasdasd"
								},
								"url": {
									"raw": "http://localhost:8080/soup-request/save-soup",
									"protocol": "http",
									"host": [
										"localhost"
									],
									"port": "8080",
									"path": [
										"soup-request",
										"save-soup"
									]
								}
							},
							"response": []
						}
					]
				}
			]
		}
	]
}