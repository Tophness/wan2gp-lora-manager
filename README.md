# LoRA Manager for WanGP

A [WanGP](https://github.com/deepbeepmeep/Wan2GP) plugin that adds two tabs:

- **LoRA Manager**: browse your local LoRAs, review their trigger words and recommended strength, and add them to the generator.
- **CivitAI Browser**: search CivitAI, preview models and their samples, and download LoRAs and checkpoints straight into WanGP.

## Installation

In WanGP, open the **Plugins** tab, choose **Download from GitHub**, and enter this repository's URL. Restart WanGP when prompted.

To install by hand, clone the repository into WanGP's `plugins` folder and restart WanGP.

Updating the plugin keeps your settings and API key. They are stored in `settings.json`, which is not part of the repository.

## CivitAI API key

Some downloads and NSFW content need a CivitAI API key.

1. Create a key at [civitai.com/user/account](https://civitai.com/user/account), under **API Keys** → **Add API key**.
2. In WanGP, open **LoRA Manager** → **⚙️ Settings**, paste the key, and click **💾 Save Settings**.

The key is saved in `settings.json` in the plugin folder and is used by both tabs.

## LoRA Manager tab

### Library (left)

- Pick a **Category** (a LoRA folder; each shows the models that use it) or **All LoRAs**.
- LoRAs are shown as thumbnails labelled with their CivitAI titles. LoRAs without CivitAI info show their file name.
- **🔄 Refresh** rescans the folders. Use it after downloading a new LoRA.
- **🔄 Update Metadata** looks up every LoRA in the category on CivitAI by file hash. It saves the title, trigger words and a preview for each one.

**Settings:**

- **Auto-fetch from CivitAI on select**: look up a LoRA's info when you click it, if it has none yet.
- **Preview Download Mode**: save previews as a still image or as the original video or image.

### Details and apply (right)

Click a LoRA in the library to open its details.

- **Title and description** come from CivitAI.
  - **🌐 Fetch / Update CivitAI Info** refreshes them.
  - **🔍 Open in CivitAI Browser** shows the model in the other tab.
- **Trigger Words** are filled from CivitAI and can be edited. Edits are saved to the LoRA's `.lset` file.
  - **↺ Reset to default** restores CivitAI's trigger words.
  - **📋 Copy to Clipboard** copies them.
  - Untick **Add to prompt** to leave the prompt unchanged.
- **LoRA Multiplier** defaults to 1.0. Many LoRAs recommend a different strength, so check the description. WanGP formats such as `0.8;0.5` (per phase) work too. Untick **Set multiplier** to leave the generator's multipliers unchanged.
- **✨ Apply and Switch to Generator** adds the LoRA and opens the generator.
- **➕ Apply and Stay Here** adds the LoRA and stays on this tab, so you can add several LoRAs in a row.

When you apply a LoRA:

- Its trigger words are added to the end of every prompt line. Comment lines starting with `#` are skipped.
- The LoRA and its multiplier are added to the generator's LoRA settings.
- Applying a LoRA that's already in the generator updates it rather than adding it twice.
- A LoRA can only be applied when the model selected in the generator uses that LoRA's folder.

### LoRAs in the generator

The list below the details pane shows the LoRAs currently in the generator, with their multipliers and any trigger words added from this tab.

- It is filled the first time the tab is opened, and after each apply.
- If you change LoRAs in the generator, click **🔄 Sync from Generator** to refresh it.
- LoRAs that weren't added from this tab show **—** for trigger words.

> ⚠️ Always check the prompt and LoRA settings in the generator before generating. Some models use a strict prompt format (for example MiniMax, with separate sections), so you may need to move trigger words into the right section by hand.

## CivitAI Browser tab

### Searching

- The **Search** box accepts keywords, `@username` (a creator's models), a model ID, or a CivitAI model URL. Press Enter or click **Search / Browse**.
- Leave the box empty to browse.
- **Sort** orders results by Relevance, Highest Rated, Most Downloaded, Most Liked, Most Collected, Most Discussed or Newest.
- **Period** limits results to a time range. It applies only when browsing without a search term, and is greyed out while you type one.
- **Types** limits results to model types such as LoRA or Checkpoint.
- **Base Models** limits results to models built for specific base models.
  - The list is fetched from CivitAI each time WanGP starts, so new base models appear automatically.
  - Type in **Find Base Models** to narrow the list, then use **➕ Select all matches** to pick every match at once (for example, all "Wan" models). **✖ Clear selection** empties the selection.
- **NSFW** includes NSFW results. NSFW thumbnails stay hidden in the results grid.
- **Hide Paid** removes models that need payment. Paid models otherwise show a **$** badge.
- **Results per page** can be 20, 40, 60 or 100. Use **◀ Prev** / **Next ▶** above or below the results to change pages.

Your search settings are remembered between sessions.

### Model details and downloading

Click a result to see its details.

- The **title** links to the model page on CivitAI, and the **creator** links to their profile.
- Choose a **Version** and **File**.
- Each sample image or video has a **View on CivitAI ↗** link to its post, where you can read generation settings and comments.
- **Target Folder / Category** is filled with the LoRA folder that matches the model's base model, and can be changed.
- **Download to Wan2GP** downloads the file.
  - LoRAs are saved with their CivitAI info and trigger words, so they're ready in the LoRA Manager.
  - Full checkpoints get a WanGP finetune definition, when the base model maps to a WanGP architecture.

Links to NSFW models and images open on civitai.red. All other links open on civitai.com.

## Files the plugin creates

| File | Location | Contents |
|---|---|---|
| `settings.json` | plugin folder | API key and saved settings |
| `civitai_enums_cache.json` | plugin folder | last base model list fetched from CivitAI |
| `<lora>.lset` | next to each LoRA | trigger words and multiplier (WanGP preset format) |
| `loras_metadata/` | WanGP folder | CivitAI info for each LoRA |
| `icons/lora_previews/` | WanGP folder | preview thumbnails |

## Troubleshooting

- **A LoRA I just downloaded isn't listed:** click **🔄 Refresh** under the library.
- **"This LoRA is in the 'x' folder…" when applying:** switch the generator to a model that uses that LoRA folder, then apply again.
- **Debug logging:** set the environment variable `LORA_MANAGER_DEBUG=1` before starting WanGP to print detailed plugin logs in the terminal. API keys are never logged.

See [CHANGELOG.md](CHANGELOG.md) for what's new.
