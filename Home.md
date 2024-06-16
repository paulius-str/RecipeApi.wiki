# Instructions:
	Make sure you have .NET 6.0 installed and run RecipeAPI project from Visual Studio.
	Data update threshold can be set in appsetting.json file by editing "DataUpdateThresholdInMinutes" property.
	## Endpoints:
		GET  /recipes/{recipeId}				Returns recipe by Id
		GET  /recipes?pageNumber=1&pageSize=50			Returns paged list of recipes, default pageNumber=1, pageSize=30
		GET  /recipes/favorites?pageNumber=1&pageSize=30	Returns paged list of favorite recipes, default pageNumber=1, pageSize=30
		POST /recipes/favorites?recipeId={recipeId}		Marks recipe as favorite by Id
		DEL  /recipes/favorites?recipeId={recipeId}		Removes recipe from favorites by Id
