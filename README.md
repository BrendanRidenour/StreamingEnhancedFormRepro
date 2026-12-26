# Pressing Enter twice on one button of a [StreamRendering] page runs a different button's action the second time

Repro for a dotnet/aspnetcore issue: on a page with `[StreamRendering]`, the response to an enhanced form post can turn the focused button into the button of a neighboring form. Pressing Enter twice on Archive runs Archive, then Delete. The same components on a page without `[StreamRendering]` run Archive both times.

The first commit is the unmodified `dotnet new blazor -int None --no-https -n Repro` output. The second commit adds `ActionList.razor`, `ActionForm.razor` and `Notice.razor` in `Repro/Components/Pages`, the `/streamed` and `/not-streamed` pages, two nav links and this README.

## Run

```
cd Repro
dotnet run
```

Open http://localhost:5044/streamed. The page shows three buttons: Delete, Archive and Share. Each one is an `ActionForm` component with its own enhanced form. Its handler only redirects back to the page with `?ran=` and the button's name, and a `Notice` component above the buttons then shows what ran and when.

## Steps

1. Press Tab until Archive has focus, then press Enter. The notice says `Archive ran`, but focus is now on Delete.
2. Press Enter again. The notice says `Delete ran`.
3. Open http://localhost:5044/not-streamed and repeat. The only difference is that this page has no `@attribute [StreamRendering]`. Focus stays on Archive, and the notice says `Archive ran` both times, with a new time after the second press.

To start over, click Streamed in the menu or open http://localhost:5044/streamed again. Only the post that makes the notice appear moves the focus.

Starting on Share runs Share, then Archive. Starting on Delete loses focus, so the second Enter does nothing.

## Expected

The focused button is still Archive after the first post, as it is on `/not-streamed`, so the second Enter runs Archive again.

## Cause

On a page with `[StreamRendering]`, the server writes a `<!--bl:N-->` comment before each component and a `<!--/bl:N-->` comment after it. `N` is the component id, a number given out in the order the components are created. The notice is created before the forms, so it takes the id Delete had, and each form's id goes up by one: Delete, Archive and Share go from 24, 25 and 26 to 25, 26 and 27.

When `blazor.web.js` merges the response into the page, a comment whose text changed counts as an edit, but any two `<form>` elements count as equal, whatever they contain. With three forms, lining up the equal ids takes fewer edits than changing every form's comments, so the old Archive form (25) is merged with the new Delete form (25). The focused button is kept, and becomes the Delete button.

Wrapping each `<ActionForm />` in its own `<div>` in `ActionList.razor` avoids it.
