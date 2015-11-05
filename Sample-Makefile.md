A sample `Makefile` with taft might look something like this:

````make
# Build a single page

build/%.html: _content/%.html _helpers/helpers.js _layouts/myLayout.handlebars _data/data.yaml
	taft --helper _helpers/helpers.js \
             --partial '_partials/*' \
             --layout '_layouts/*' \
             --default-layout myLayout \
             --data _data/data.yaml \
````