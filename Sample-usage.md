Here's how I use this app for my Agda curse at ELTE:

## Generating Canvas API token
Head to <https://canvas.elte.hu/profile/settings> and click on _Új hozzáférési jegyzék_ (_New usage access_) under _Jóváhagyott alkalmazás-integrációk:_ (_Approoved application-integrations:_).

## Local configuration
### Software requirements
Deno is required

<https://deno.land/manual/getting_started/installation>

It can be downloaded as a self-contained executable.

### Environment variables
Here is what I have in my `.bashrc`:
```bash
export CANVAS_TOKEN=# censored
export CANVAS_COURSE=20697 # course ID
export CANVAS_TEST_USER=286968 # user ID
```

### Evaluation script
It should be an executable, I like bash.

```bash
#!/usr/bin/bash
```

The app creates a temporary directory, downloads all the solutions there, and executes the script in that dir. I'm going to do all the evaluations in a clean environment, thus I'm creating a subdirectory for that.

```bash
workdir="work"
mkdir -p "$workdir"
```

The tasks are built for a single `.agda` file submitted. If a user uploads a file (for ex. `file.agda`) to Canvas twice, it'll be renamed to `file-2.agda`, so we can't rely on filename.

Here's how I select the file:
```bash
agda_file="$(ls *.agda)"
if [ 1 -ne "$(echo "$agda_file" | wc -l)" ]; then
        echo "Expected exactly 1 agda file, but found $(echo "$agda_file" | wc -l)."
        exit 1
fi
```

In this course using postulates are strictly disallowed, although I don't want to use the `--safe` agda flag because I like `--allow-unsolved-metas`.

```bash
if grep postulate "$agda_file" >/dev/null; then 
        echo "The solution has the string 'postulate' - suspicious, failing."
        exit 1
fi
```

Some hacks to correctly setup the environment:
- The module name can be figured out from the rubric title, which will be the filename
- We should provide the `lib.agda`

```bash
zh_module_name="${RUBRIC_TITLE%% *}"

cp "$agda_file" "$workdir/$zh_module_name.agda"
cp "$(dirname "$0")/../../lib.agda" "$workdir"
```

The rubric description is provided on stdin (with `<br>`s replaced by newlines)

```bash
cat >"$workdir/zh-test.agda" <<AGDA
module zh-test where
open import lib
import ${zh_module_name}

AGDA
cat >>"$workdir/zh-test.agda"
```

The environment is not cleaned up between multiple criterions, just between submissions.
This behaviour has both drawbacks and advantages.

```bash
pushd "$workdir" >/dev/null
agda "$@" zh-test.agda
result=$?
popd >/dev/null
rm -r "$workdir"

exit $result
```

#### Full code

Saved as `ttt_private/2021aut/t2/evaluate.sh`.

```bash
#!/usr/bin/bash

workdir="work"
mkdir -p "$workdir"

agda_file="$(ls *.agda)"
if [ 1 -ne "$(echo "$agda_file" | wc -l)" ]; then
        echo "Expected exactly 1 agda file, but found $(echo "$agda_file" | wc -l)."
        exit 1
fi

if grep postulate "$agda_file" >/dev/null; then 
        echo "The solution has the string 'postulate' - suspicious, failing."
        exit 1
fi

zh_module_name="${RUBRIC_TITLE%% *}"

cp "$agda_file" "$workdir/$zh_module_name.agda"
cp "$(dirname "$0")/../../lib.agda" "$workdir"

cat >"$workdir/zh-test.agda" <<AGDA
module zh-test where
open import lib
import ${zh_module_name}

AGDA
cat >>"$workdir/zh-test.agda"

pushd "$workdir" >/dev/null
agda "$@" zh-test.agda
result=$?
popd >/dev/null
rm -r "$workdir"

exit $result
```

## Canvas
Create a rubric like this:
![](https://i.imgur.com/MCoXdYN.png)

Title: `zh07`  
Criterion1 title: any  
Criterion1 description:
```agda
test-left : Eq ({X : Set} → ¬ ¬ ¬ X → ¬ X) (π₁ zh07.task1) λ z z₁ → z (λ z₂ → z₂ z₁)
test-left = refl
```
Criterion1 rating1 description: any  
Criterion1 rating1 points: 0.5  
Criterion1 rating2 description: any  
Criterion1 rating2 points: 0  
Criterion1 total points: 0.5  
...

The app gives only 0 or total for every criterion. Script stdout is shown to user.

## Invoking the app
### Three commands in a row
First test if everything is OK:

(`--test` means we should use the test user)
```bash
deno run --allow-net --allow-env --allow-read --allow-write --allow-run ~/IdeaProjects/canvas-eval-2/app.ts --cmd "/home/led/ttt_private/2021aut/t2/evaluate.sh --allow-unsolved-metas" -a 163254 --test
```
Then evaluate all submissions:
```bash
deno run --allow-net --allow-env --allow-read --allow-write --allow-run ~/IdeaProjects/canvas-eval-2/app.ts --cmd "/home/led/ttt_private/2021aut/t2/evaluate.sh --allow-unsolved-metas" -a 163254 --output assessment-plan.json
```
Finally upload the plan:
```bash
deno run --allow-net --allow-env --allow-read --allow-write ~/IdeaProjects/canvas-eval-2/app.ts -a 163254 --input assessment-plan.json
# or if you are lazy, just replace `--output` to `--input`
```

### Notes
- If you neither supply `--input` nor `--output`, the app both evaluates and uploads.
- `--verbose` results in writing to some JSON files in the working dir
- `--verbose` shows intermediate JSON data, like how much points a submission got
- Most of the env vars can be also specified by arguments
- `-h` does not work (yet), look at the source for usage