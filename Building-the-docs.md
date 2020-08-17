# prerequisites
  - Install [jekyll](https://jekyllrb.com/docs/installation/)

# to generate
from repository root run
```
cd docs
./docify.lisp index.markdown :lang
bundle install
bundle exec jekyll serve
```
output of bundle exec command will tell you the url for the local server running the docs, default is `localhost:4000`