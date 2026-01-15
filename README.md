# Wine Describer
This project is an example of setting up a very simple python app for the web that takes up to two photos of a wine bottle and then calls a free AI API to describe the wine and enter the following fields automatically:

- Name
- Winery
- Vintage
- Region
- Country
- Color

The description reads as a classical wine description, for example:

"This wine is a full-bodied red wine with a deep ruby color. It has a complex nose of dark fruits, spices, and herbs. The palate is rich and velvety, with flavors of black cherries, dark chocolate, and vanilla. The finish is long and satisfying, with a hint of pepper and spice."

The AI API is allowed to use world knowledge to enrich this description, but the extracted info from the label should always have precedence

The is very simple, no database, no user management, no state. Just a simple flow:

1. Upload up to two photos of the wine bottle
2. Call AI API to describe the wine
3. Enter the fields automatically
4. Show the result
The result will not be persisted, it will only be shown in the browser. For UI aspects, it just use an online reference to bootstrap's css and js files. It uses as minimal JS a humanely possible and relies only on python without any frameworks. The code is as short and concise as possible, while ensuring readability for people new to coding - There is no code golf or "clever" code here, just a simple prototype that can be easily understood and modified.