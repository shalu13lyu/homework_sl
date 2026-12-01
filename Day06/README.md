# Day 06 — EM Vesicle Counter

I extended my Day 04 Flask app to calculate vesicle density in a selected hole. The app uses the image’s pixel size to calculate the hole area in µm² and divides the vesicle count by that area. This makes it easier to compare holes of different sizes.

## Run locally

Open a terminal in the `day06` folder and run:

```cmd
py -m pip install -r requirements.txt
py app.py
```

Open the address shown in the terminal. Upload an EM image, select a hole, enter the image’s pixel size in Å/pixel, and click **Analyze**. The app displays the vesicle count, hole area, and density in vesicles per µm².
