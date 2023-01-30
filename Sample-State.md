````javascript 

{

    entities: {
        users: {
            1: {
                id: 1,
                first_name: user_1_first_name,
                reviews: [review_id, review_id]
            },
            2: {
                id: 2,
                first_name: user_2_first_name,
                reviews: [review_id, review_id]
            }
        },
        reviews: {
            1: {
                id: 1,
                yapper_id: user_id,
                business_id: business_id
            },
            2: {
                id: 2,
                yapper_id: user_id,
                business_id: business_id
            }
        },
        businesses: {
            1: {
                id: 1,
                business_name: business_1_name,
                reviews: [review_id, review_id]
            },
            2: {
                id: 2,
                business_name: business_2_name,
                reviews: [review_id, review_id]
            }
        }
    },
    session: {
        currentUser: user_id
    }, 
    ui: {
        modalOpen: false,
        loading: false 
    },
    errors: {
        userErrors: ["Must be signed in or create an account to perform this action."],
        sessionErrors: ["Invalid email or password"], 
        reviewErrors: ["Review must be longer than 60 characters. Please be as detailed as possible in your descriptions."],
        businessErrors: ["You cannot remove review"]
    }

}