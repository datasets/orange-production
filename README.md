America's orange harvest has fallen by four fifths since 1998. For years it grew more oranges than any other country. Now it grows fewer than Egypt. This dataset shows how many oranges each country grew, and on how much land, by year since 1961.

## What stands out

- **America has fallen to eighth.** It harvested 12.4 million tonnes in 1998 and 2.5 million in 2024. Its last three harvests are its smallest since at least 1961. It was the biggest grower every year from 1961 to 1978.
- **A tiny insect helped to do it.** It spreads citrus greening, a disease that [kills most trees within a few years and has no cure](https://www.aphis.usda.gov/plant-pests-diseases/citrus-diseases/citrus-greening-and-asian-citrus-psyllid).
- **The trees that are left give less.** An American hectare gave 37 tonnes of oranges in 1998 and 17 in 2024.
- **Brazil grows almost a quarter of the world's oranges,** six times as many as America.
- **China grew almost no oranges in 1961.** Now it grows three times as many as America.
- **Egypt passed America in 2022.** Its harvest has more than doubled since 2000, to about 4.2 million tonnes.

## Data

- `data/countries.csv`: one row per country and year, with the harvest in tonnes, the land in hectares, the yield and the share of the world's harvest.
- `data/world.csv`: the same for the whole world.

## Caveats

- **China's figures are not official.** FAO takes them from other sources or estimates them, and Egypt's for 2024 too. The status columns say which.
- **These are oranges only,** not mandarins, lemons or grapefruit.
- **The file runs to 2024.** FAO publishes each year's figures about a year later.

## Source and licence

FAO. 2025. [FAOSTAT: Crops and livestock products](https://www.fao.org/faostat/en/#data/QCL). Accessed on 27 December 2026. Licence: CC-BY-4.0. FAO's [database terms](https://www.fao.org/contact-us/terms/db-terms-of-use/en/) add that the data must not be used to suggest FAO's endorsement or to promote a company or its products. We kept the orange rows, put the figures side by side and worked out each country's share of the world's harvest; FAO does not endorse this copy.

See also [avocado production by country](https://datahub.io/core/avocado-production) and [blueberry production by country](https://datahub.io/core/blueberry-production).

## Upkeep

Updated annually: a job looks for FAO's new file five times a year and checks that the countries add up to FAO's total. Figures quoted here and in the chart text are for 2024 unless they say otherwise.
