# Sample State:
```js
{
        entities: {
		users: {
			1: {
				id: 1,
				email: 'visitingstar@gmail.com',
                                username: 'gueststar'
			}
                        2: {
				id: 2,
				email: 'gorillaglue@gmail.com'
				username: 'Jumper Jack'
			}
		},
		products: {
			50: {
				id: 1,
				name: "Requiem Arrow",
				price: "$40",
				imageUrl: ""
			}
                        51: {
				id: 2,
				name: "Stand Disc",
				price: "$200",
				imageUrl: ""
			}
		},
                cart: {
			50: {
				id: 30,
				productId: 50,
				ownerId: 1
			}
                }		
	},
	session: {
		currentUser: 1
	},
	ui: {
		modalOpen: false
	},
	errors: {
		session: [],
                products: [],
                cart: []
	}
}
```