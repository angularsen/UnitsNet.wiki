So you want to add a unit that is not yet included in Units.NET? Great! Let me show you how.

I assume you already know the basics of github and how forking and pull requests work.

# Code Style
It is important to follow the coding style. That means the capitalization and pluralization of names, formatting, spacing and so on. I generally stick to the default C# convention as dictated by the ReSharper Visual Studio extension.
If you are unsure, look at similar classes or pieces of code in the project and try to match it. If you are still not sure, don't hesitate to contact me.

# Example: Adding Nanograms to the Existing Mass Class
1. Add the Nanograms property (plural)

        public double Milligrams
        {
            get { return Kilograms*1E6; }
        }

2. 