# Eval suite

Eight test conversations for this plugin: five positive ones, one per task skill (find a home, analyse an area, find a
car, check a price, compare listings), and three negative ones (the owner's phone number is never given, nothing is
invented for a city outside Israel, an unrelated request uses no skill and no tool).

The tool answers in these conversations are recorded in advance and kept under `mocks/dili/fixtures/`;
`mocks/dili/_tools.json` is the recorded tool list. In the recordings the seller's name, the free-text description and
the house number are removed from listings. A case that needs a different answer has its own `mocks/dili/` folder with
the recording beside it. The prompts of `compare-three` and `negative-owner-phone` name the codes of the recorded
listings.
