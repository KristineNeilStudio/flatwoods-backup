# Flatwoods garden backup

A copy of the garden plan, made every night by the "Nightly backup" job in the flatwoods repository. Each table of the plan is one CSV file, which opens in any spreadsheet.

## Going back to an earlier day

This repository's history is the day-by-day backup. A night when something in the plan had changed adds one entry, named for its date; a night when nothing changed adds none. On GitHub, open a file, choose History, and pick the day to see that file as it was.

## Reading the files

- The first line of each file is its column names. Every line after it is one row.
- An empty cell means nothing was typed there. A cell holding only "" is a text that was typed and then emptied.
- A tick is true or false.
- A date is written year first: 2027-05-17.
- A time is written in UTC: 2027-04-05 14:01:00+00.
- A list is written in braces: {NW,SE}.
- Rows are always in the same order (by id, where a table has one), so the same plan always makes the same file.
- The job writes these files. A CSV file added here by hand is taken away the next night; other files are left alone.

## The files

### changes.csv

One row per change saved to the plan, by the site or by Claude.

- `id`: The change's number, counting up.
- `made_at`: When it was saved.
- `made_by`: Who made it: site or claude.
- `what`: What changed, as a sentence.

### crop_pairs.csv

One row per Avoid with or Good with link between two crops. A link counts in both directions.

- `crop_id`: One crop's id, from crops.csv.
- `other_crop_id`: The other crop's id, from crops.csv.
- `kind`: Avoid with or Good with.
- `removed`: true when the link was taken away. Links are marked removed, never deleted.

### crops.csv

One row per kind of plant.

- `id`: The crop's id, which other files use to point at it.
- `name`: The crop's name.
- `weeks_from_last_frost`: Weeks after the last spring frost that it is planted; a minus number is before it.
- `fixed_month`: For a crop planted on a set date in the fall before the season: the month.
- `fixed_day`: For a crop planted on a set date in the fall before the season: the day of the month.
- `frost`: How much frost it takes: Tender, Half-hardy or Hardy.
- `starts_as`: How it starts: seed sown outdoors, seed started indoors, a bought plant, or cloves or sets.
- `weeks_indoors`: Weeks it grows indoors before planting out.
- `picking_window_days`: Days it can be picked for once it is ready.
- `family`: Its plant family.
- `plate`: Its plate size, XS to XL: how much room one plant takes.
- `height_in`: Its height in inches.
- `support`: What can hold it up, in the order to try them: Cage, Tower, Trellis.
- `sun_note`: A note on the sun it needs.
- `perennial`: true when it comes back every year.
- `flower`: true when it is a flower.
- `yield_per_plant`: What one plant gives, with where the number came from. For reference only.
- `retired`: true when it is no longer grown. Crops are retired, never deleted.

### frost_log.csv

One row per year: the frosts actually seen. The plan doesn't read it.

- `id`: The Frost log row's id, which other files use to point at it.
- `year`: The year.
- `last_spring_frost`: The last spring frost seen that year.
- `first_fall_frost`: The first fall frost seen that year.
- `notes`: Notes.

### layout_version.csv

A single row: the Layout version, a counter that goes up by one with every change to the Layout.

- `only_row`: Always true; it keeps the table to one row.
- `version`: The count.

### log.csv

One row per job done.

- `id`: The Log row's id, which other files use to point at it.
- `planting_id`: The planting's id, from plantings.csv.
- `job`: The job: Start indoors, Pick up plants or Plant.
- `sowing`: Which sowing of the planting the job was for.
- `planned_for`: The day the job was planned for.
- `done_on`: The day it was done.
- `undone_on`: The day Not done was pressed, when Done was pressed by mistake. Such a row no longer counts.

### pieces.csv

One row per piece: the part of a sowing that sits in one spot in a bed.

- `id`: The piece's id, which other files use to point at it.
- `sowing_id`: Its sowing's id, from sowings.csv.
- `bed`: The bed it is in.
- `x_in`: Inches east of the bed's northwest corner.
- `y_in`: Inches south of the bed's northwest corner.
- `deep`: How many plants deep it is, north to south.
- `plants`: How many of the sowing's plants are in this piece. Empty means all of them.
- `stagger`: true when its rows are staggered.
- `pot_size_in`: For a pot: its width in inches.

### plantings.csv

One row per thing going in the ground.

- `id`: The planting's id, which other files use to point at it.
- `name`: Its own label, when it has one; otherwise the app shows the seed's or crop's name.
- `crop_id`: Its crop's id, from crops.csv.
- `seed_id`: Its seed's id, from seeds.csv.
- `season`: The year it is picked.
- `days_between`: Days between one sowing and the next.
- `fall_sowing`: true when it is sown for fall.
- `planting_date`: Its own planting date, when one was typed instead of the crop's timing.
- `how_it_went`: The journal: how it went.

### schema_migrations.csv

One row per change made to the tables themselves. It says which version of the app's tables this backup holds.

- `version`: The file that made the change.
- `applied_at`: When it was applied to this database.

### seed_candidates.csv

One row per variety under review.

- `id`: The seed candidate's id, which other files use to point at it.
- `name`: The variety's name.
- `crop_id`: Its crop's id, from crops.csv.
- `current_seed_id`: The seed it would replace, from seeds.csv.
- `seller`: Who sells it.
- `link`: Its page on the seller's site.
- `days_to_maturity`: Days until it is ready, as the seller counts them.
- `first_harvest`: The first day it could be picked.
- `heirloom`: Heirloom, Open-pollinated or Hybrid.
- `organic`: Yes, No or Unknown.
- `proven_in_cool_short_seasons`: Yes, No or Unknown.
- `appalachian_or_regional`: Yes or No.
- `fits_a_4x8_bed`: Yes or No.
- `local_seller`: Yes or No.
- `in_stock`: Yes, No or Unknown.
- `disease_or_bolt_resistance`: Yes, No, Not relevant or Unknown.
- `ready_before_frost`: Yes, Tight or No.
- `decision`: Undecided, Pick or Pass.
- `sources`: Where the answers came from.
- `note`: A note.

### seeds.csv

One row per variety bought.

- `id`: The seed's id, which other files use to point at it.
- `name`: The variety's name.
- `crop_id`: Its crop's id, from crops.csv.
- `company`: Who sells it.
- `link`: Its page on the seller's site.
- `type`: Heirloom, Open-pollinated, Hybrid or Seed potato.
- `organic`: true when it is organic.
- `days_to_maturity`: Days until it is ready, as the seller counts them.
- `counted_from`: What those days are counted from: Seed in or Planting out.
- `catalog_says`: What the catalog says about it.
- `ordered`: true once it is ticked Ordered on the Shopping list.
- `order_by`: The date to order it by, when one was typed.
- `order_note`: A note about ordering it.
- `photo`: The link to its photo.
- `retired`: true when it is no longer grown. Seeds are retired, never deleted.

### settings.csv

One row per season.

- `id`: The season's id, which other files use to point at it.
- `name`: The season's name.
- `last_spring_frost`: The last spring frost date every planting day is counted from.
- `first_fall_frost`: The first fall frost date the season ends on.
- `trellis_beds`: The beds with a trellis down their middle.
- `is_current`: true on the season being planned.

### snapshots.csv

One row per snapshot: a named copy of the Layout at one moment.

- `id`: The snapshot's id, which other files use to point at it.
- `name`: The snapshot's name.
- `taken_at`: When it was taken.
- `taken_by`: Who took it: site or claude.
- `layout`: The Layout it holds: every sowing's pieces, plants, own day, and dropped and pinned state.

### sowings.csv

One row per sowing of a planting.

- `id`: The sowing's id, which other files use to point at it.
- `planting_id`: Its planting's id, from plantings.csv.
- `number`: Which sowing of the planting it is: 1 is the first.
- `plants`: How many plants. 0 means the sowing was dropped; it is kept so it can be put back.
- `planting_day`: This sowing's own planting day, when it has one.
- `unpinned`: true when a planted sowing was unpinned so it can move again.

### supplies.csv

One row per thing to buy that isn't a seed.

- `id`: The supply's id, which other files use to point at it.
- `name`: What it is.
- `company`: Who sells it.
- `link`: Its page on the seller's site.
- `quantity`: How many to buy.
- `unit`: What the quantity counts.
- `year`: The season it is bought for.
- `ordered`: true once it is ticked Ordered on the Shopping list.
- `price_each`: The price of one.
- `notes`: Notes.
- `retired`: true when it is no longer needed. Supplies are retired, never deleted.

## Left out

- `sign_in_codes`: Claude's sign-in, not the plan: one-time codes, each used once.
- `claude_tokens`: Claude's sign-in, not the plan: what keeps Claude signed in.
- `wrong_passwords`: Claude's sign-in, not the plan: the times a wrong garden password was typed.
- `dry_run_import`: Only in the test database: the mark the Notion dry run leaves when it fills it.
- `site_wrong_passwords`: The site's password box, not the plan: the times a wrong garden password was typed, and from which internet address.
