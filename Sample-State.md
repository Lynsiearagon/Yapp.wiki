````javascript 

{

    entities: {
        users: {
            1: {
                id: 1,
                first_name: user_1_first_name,
                last_name: user_1_last_name,
                email: user_1_email,
                photo_url: image,
            },
            2: {
                id: 2,
                first_name: user_2_first_name,
                last_name: user_1_last_name,
                email: user_1_email,
                photo_url: image,
            }
        },
        yapps: {
            1: {
                id: 1,
                star_rating: 1-5,
                body: body
                yapper_id: user_id,
                business_id: business_id
            },
            2: {
                id: 2,
                star_rating: 1-5,
                body: body
                yapper_id: user_id,
                business_id: business_id
            }
        },
        businesses: {
            1: {
                id: 1,
                business_name: business_1_name,
                location: address, 
                opening_hours: hour,
                closing_hours: hour,
                phone_number: ###-###-####, 
                cuisine: cuisine, 
                price: $ - $$$$, 
                website_link: link, 
                about_business: body, 
                reviews: [review_id, review_id]
            },
            2: {
                id: 2,
                business_name: business_2_name,
                location: address, 
                opening_hours: hour,
                closing_hours: hour,
                phone_number: ###-###-####, 
                cuisine: cuisine, 
                price: $ - $$$$, 
                website_link: link, 
                about_business: body,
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
        reviewErrors: ["Review must be longer than 100 characters. Please be as detailed as possible in your review."],
        businessErrors: ["You cannot remove review"]
    }

}