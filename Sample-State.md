# Sample State:
```js
{
        entities: {
		users: {
			1: {
				id: 1,
				email: 'visitingstar@gmail.com'
			}
                        2: {
				id: 2,
				email: 'gorillaglue@gmail.com'
				username: 'Jumper Jack'
			}
		},
		items: {
			1: {
				id: 1,
				name: "Requiem Arrow",
				price: "$40",
				imageUrl: ""
			}
                        2: {
				id: 2,
				name: "Stand Disc",
				price: "$200",
				imageUrl: ""
			}
		},
                carts: {
			1: {
				id: 1,
				itemIds: [1,2],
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
		login: ["Invalid Credentials"]
	}
}
```