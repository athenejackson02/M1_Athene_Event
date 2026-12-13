A Google Colab / Python notebook (using Google Earth Engine) that:
- maps flood extent from Sentinel-1 SAR (descending, IW, VV; Lee speckle filter, slope mask, -19 dB water threshold plus 3 dB backscatter-decrease change detection);
- builds cloud-masked Sentinel-2 median NDVI composites (Aug 2023 and September 2024) and calculates NDVI change;
- compares NDVI change inside and outside the mapped flood areas, alongside CHIRPS rainfall and a threshold-sensitivity test.

#**To what extent did Storm Daniel (5–9 September 2023) inundate Eastern Thessaly, Greece, as mapped from Sentinel-1 SAR change detection between 6 and 18 September 2023, and how did such flooded areas differ from non-flooded areas in vegetation change (Sentinel-2 NDVI, August 2023 to September 2024)?**

<img width="1115" height="634" alt="Screenshot 2026-12-13 at 10 57 28" src="https://github.com/user-attachments/assets/b51f9171-3727-40b8-a16a-2a16563577b2" />

<img width="968" height="526" alt="Screenshot 2026-12-13 at 10 53 39" src="https://github.com/user-attachments/assets/ea1bf9a7-c019-4ad1-9d57-b9b05f086ad4" />

Results
1. **Flood extent:** about 111 km² of the study area was flooded on 13 September, falling to about 34 km² by 18 September.
2. **Vegetation change:** flooded areas showed a much larger NDVI decrease (about -0.26 on 13 Sept and -0.20 on 18 Sept masks) than non-flooded areas (about -0.02).
