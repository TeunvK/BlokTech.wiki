# API
Since my application is based around TV-show, I've started looking for an API with TV-shows and found [this](https://www.episodate.com/api) one. 
## Endpoints 
- It has the most popular TV-shows
- Search (search trough the db)
- Show details (request specific details of a certain show)
  
An example of a show's data  
  
![image](https://user-images.githubusercontent.com/60609760/162924419-8c67aa00-f9fc-4809-816b-08c2c193239c.png)


# Including it in my application  

## JavaScript
Fetching the data 
````js
async function getTvShows(query){
	try{
		//fetch api and turn it into json
		const res = await fetch(`https://www.episodate.com/api/search?q=${query}`);
		const data = await res.json();
		const result = await data.tv_shows.map(test => test);
		generateShowList(result);
	} catch (err) {
		console.error('Fetch error:', err);
	}
}
````

## Displaying the the show in HTML (HBS)
````js
function generateShowList(result){
	showList.innerHTML = '';
	result.forEach(result => {
		const element = document.createElement('li');
	
		const inputType = document.createElement('input');
		inputType.setAttribute('type', 'checkbox');
		inputType.setAttribute('id', result.permalink);
		inputType.setAttribute('class', 'img-checkbox');
		inputType.setAttribute('value', result.id);
		inputType.setAttribute('name', 'showId');

		const labelContainer = document.createElement('label');
		labelContainer.setAttribute('for', result.permalink);

		const imgThumbnail = document.createElement('img');
		imgThumbnail.setAttribute('src', result.image_thumbnail_path);

		showList.appendChild(element);

		element.appendChild(inputType);
		element.appendChild(labelContainer);

		labelContainer.appendChild(imgThumbnail);
	});
}
````
## Final output
fetching the API and displaying the results in HTML would look something like this:  
![image](https://user-images.githubusercontent.com/60609760/162926077-1d05a3d9-e293-46aa-a2c0-bc27c6ad3b4e.png)

