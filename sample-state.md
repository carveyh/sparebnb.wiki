```js
{
  entities: {
		users: {
			1: {
				id: 1,
				first_name: 'Jane', last_name: 'Sorenson',
				country_code: '1', phone_number: '615-333-1234',
				email: 'jsoren@mail.io',
				city: 'Nashville',
				state: 'Tennessee',
				zip_code: '38021'
			},
			2: {
				id: 2,
				first_name: 'Mike', last_name: 'Peanutperson',
				country_code: '1', phone_number: '510-333-1234',
				email: 'nutty@aol.com',
				city: 'Oakland',
				state: 'California',
				zip_code: '94501'
			},
			3: {
				id: 3,
				first_name: 'Draco', last_name: 'Malfoy',
				country_code: '44', phone_number: '020-7946-0000',
				email: 'superblondie@msn.org',
				city: 'Bristol',
				state: 'United Kingdom',
				zip_code: 'BS15'
			}
		},
		listings: {
			1: {
				id: 1,
				title: 'Hammock on the Hills',
				host_id: 2,
				latitude: 37.80, 
				longitude: -122.27,
				address: '33 Chestnut Drive',
				city: 'Oakland',
				state: 'California',
				zip_code: '94501',
				num_beds: 4,
				num_baths: 2,
				max_guests: 4,
				max_children: 3,
				max_pets: 1,
				check_in_time: '17.00',
				check_out_time: '10.00',
				description: 'Less than half an hour away from downtown central, three hammocks lie tucked beneath modern slate eaves outside a rustic yet minimalist house with a maximalist indoor hot spring, two modern baths and two king beds in separate rooms.',
				base_nightly_rate: '450'
			},
			2: {
				id: 2,
				title: 'Fisher"s Heaven',
				host_id: 1,
				latitude: 27.66, 
				longitude: -81.51,
				address: '9 Cherry Street',
				city: 'Tallahassee',
				state: 'Florida',
				zip_code: '32003',
				num_beds: 6,
				num_baths: 3,
				max_guests: 6,
				max_children: 0,
				max_pets: 2,
				check_in_time: '11.00',
				check_out_time: '09.00',
				description: 'Boasting 6 private rooms and a large and a professional fish cleaning table, this wharf-side angler"s paradise can"t be beat!',
				base_nightly_rate: '800'
			}
		},
		reservations: {
			45: {
				id: 45,
				reserver_id: 3,
				listing_id: 1,
				start_date: 2023-07-15,
				end_date: 2023-07-22,
				guest_num_adults: 2,
				guest_num_children: 0,
				guest_num_infants: 0,
				guest_num_pets: 0,
				base_nightly_rate: 399
			}
			58: {
				id: 58,
				reserver_id: 3,
				listing_id: 2,
				start_date: 2023-10-02,
				end_date: 2023-10-04,
				guest_num_adults: 5,
				guest_num_children: 0,
				guest_num_infants: 0,
				guest_num_pets: 2,
				base_nightly_rate: 600
			}
		},
		reservation_reviews: {
			5: {
				id: 5,
				reservation_id: 45,
				title: 'Serene Hilltop Getaway!',
				body: 'Loved forgetting the time and feeling the west coast breeze rock me gently to sleep at night. They said there were bears but we didn"t seem to notice any. Not sure where half my friends went though.',
				rating: 5,
				cleanliness: 4,
				communication: 4,
				check_in: 5,
				accuracy: 3,
				location: 5,
				value: 5
			}
		},
		guest_reviews: {
			91: {
				id: 91,
				reservation_id: 45,
				title: 'Amazing Guests',
				body: 'Very communicative and polite guests, loved interacting with them. They also left the place in great condition and were a joy to interact with. Thank you!!',
				rating: 4
			}
		}
  }
}
```