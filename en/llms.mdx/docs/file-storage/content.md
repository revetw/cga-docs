# File storage

- URL: https://revetw.github.io/cga-docs/en/docs/file-storage
- Summary: Upload and manage files such as product images, get public links and thumbnail URLs, and access them programmatically through the API.
- Product: CodeGenApps (CGA)

## Overview [#overview]

Static files in a project, such as product images and cover images, can be uploaded and organized in the console's "File Storage", and you get public links you can use directly. This page explains where files are stored, the capacity limits, how to use the console, and how to upload files from an application through the API. Files are stored in S3, and each project and each environment has its own separate directory.

| Item | Description |
| --- | --- |
| Directory | `public/{project ID}/{environment}/`, with dev and prod kept separate |
| Capacity | By plan, **development and production combined**: Free 1GB, Hobby 5GB, Pro 10GB, Business unlimited (the plans page is authoritative). The console page shows the used capacity and the limit, and uploads are rejected (`403`) once the limit is reached |
| Public link | Every file has a URL you can use directly |

## How it works [#how-it-works]

- The console obtains a temporary credential valid for 1 hour from the platform. This credential can only read, write and delete in your own project's directory, so it never touches the files of other projects.
- The browser sends files directly to S3, without passing through your project API.
- The format of the public URL is `{file domain}/public/{project ID}/{environment}/{path}`, served through CloudFront.

<Note title="Uploads in the console currently accept images only">
  The upload button in the console accepts only **image** files (`image/*`), and other types are ignored with a notice. To upload other kinds of files, use the endpoints of [Presigned URL integration](/docs/integrations).
</Note>

## Console features [#console-features]

| Feature | Description |
| --- | --- |
| Upload | You can select several at once, and the upload progress is shown. **The original file name is kept**, and when a file with the same name exists you can choose "Overwrite" (which clears the old file's CDN cache), "Auto-rename" (`photo-1.jpg`…) or "Cancel" |
| Folders | Create folders and plan with names (avoid special characters) |
| Search | Search by name |
| Preview | A thumbnail preview, showing the type, size and last modified time |
| Copy link | Copy the file's public URL |
| Download | Download to your computer |
| Rename | Change the name |
| Move | Move the selected files or folders to another folder (they cannot be moved into themselves) |
| Delete | Delete one or several, with a second confirmation, and it **cannot be undone** |
| Load more | 50 per page, and you load more by scrolling down |

<Note title="Viewers can only look">
  When the project role is viewer, the console hides upload, create folder, rename, delete and move.
</Note>

## On-the-fly image processing [#on-the-fly-image-processing]

A public URL supports processing parameters added before the path, generated on the fly by CloudFront's image processing service, so you **do not need to prepare several sizes in advance** (the syntax is the same as Thumbor):

| Goal | Form |
| --- | --- |
| Resize (proportionally, fit inside a box) | `{file domain}/fit-in/300x400/public/{project ID}/{environment}/test.png` |
| Adjust quality | `{file domain}/filters:quality(40)/public/{project ID}/{environment}/test.png` |
| Crop | `{file domain}/10x10:100x100/public/{project ID}/{environment}/test.png` |
| Combine | `{file domain}/fit-in/300x400/filters:quality(40)/10x10:100x100/public/{project ID}/{environment}/test.png` |

<Tip>
  Use reduced-quality thumbnails in product lists, and load the original only on the product page, which clearly speeds up the page. For more filters, see [Thumbor filters](https://thumbor.readthedocs.io/en/latest/filters.html).
</Tip>

## Procedure [#procedure]

### Upload a product image and write it into a column [#upload-a-product-image-and-write-it-into-a-column]

<Steps>
<Step>

### Upload [#upload]

Upload the image in "File Storage", creating a folder first if needed (for example `products/`).

</Step>
<Step>

### Copy the link [#copy-the-link]

Choose "Copy link" in the file's menu.

</Step>
<Step>

### Write it into a table [#write-it-into-a-table]

Paste the URL into a text column of a table, for example `products.image_url` (`TEXT`), edit it in [Data management](/docs/data-management), or have your application write it.

</Step>
<Step>

### Use it in the frontend [#use-it-in-the-frontend]

The frontend shows the image with the URL from that column, and adds processing parameters when a thumbnail is needed.

</Step>
</Steps>

<Important title="Store the URL in the table, not the file">
  Do not store files as `BYTEA`. Put the file in S3, and the table stores only the URL (`TEXT`).
</Important>

### Programmatic access through the API [#programmatic-access-through-the-api]

[Presigned URL integration](/docs/integrations) provides `POST /api/presignedurl` (create an upload link), `/presignedurl/download`, `/presignedurl/delete` and `/presignedurl/list`, whose operations are likewise **restricted to your project's directory**. Uploading to a file that already exists returns `409` by default, and it is overwritten only if the request carries `overwrite: true`. Listing and deleting files can only be called by the `admin` role. It suits letting users upload files from your application: first get an upload link, the frontend sends the file directly to that link, and then you write the URL into the table.

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title='It shows "AWS authentication failed" or files cannot be loaded?'>

Fetching the temporary credential failed. Check that a project is selected and that you have permission for it, then refresh and try again.

</Accordion>
<Accordion title="Some files were ignored during upload?">

The console accepts only images. Files that are not images are filtered out.

</Accordion>
<Accordion title="The copied link does not open?">

Check that the file belongs to the current environment (the directories of dev and prod are different), and that the path has not been renamed or moved.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Third-party integrations](/docs/integrations)
- [Data management](/docs/data-management)
- [Designing tables: column types](/docs/schema-designer/field-types)
