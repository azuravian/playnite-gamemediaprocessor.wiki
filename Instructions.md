## Resize

This was the first option in the processor and it's fairly self-explanatory.  You can set the max width and height and the image will be resized, but will keep the same aspect ratio.  It will not crop and it will not distort the image by default.  You can uncheck the "Keep Aspect Ratio" button and then it will allow the images to be stretched or squished to meet the new size.  The "Only Shrink" option (on by default) will only process images if they are going to get smaller in dimensions as a result.

***

## Resize and Crop

This option allows you to enter the desired width and height, along with the gravity for the crop.  Gravity can be a bit confusing, but is easy once you understand it.  It defaults to "Center", but can take any of the following entries:

* Northwest
* North
* Northeast
* East
* Southeast
* South
* Southwest
* West
* Center

Each of these represents the direction from which the image portion will remain when cropped.  For example, if you select Northwest, the portions of the image to be cropped will be from the bottom and right sides of the image, keeping everything from the top and left sides of the image.

Examples:

1. Using South:

| Before | Options | After |
| --- | --- | --- |
| ![image](https://github.com/user-attachments/assets/26f5d567-a21e-4fbe-bf24-0e2bae2df8ff) | ![image](https://github.com/user-attachments/assets/d02b29e8-d4dd-4187-9686-646cdf04b394) | ![image](https://github.com/user-attachments/assets/427d1e02-55be-41b4-9f10-ed5e3527988e) |

2. Using West:

| Before | Options | After |
| --- | --- | --- |
| ![image](https://github.com/user-attachments/assets/5377a807-9955-4d0c-88e5-b37c02dccffd) | ![image](https://github.com/user-attachments/assets/2a568fd8-8e02-40e1-ab70-27e9da21337c) | ![image](https://github.com/user-attachments/assets/05c11e0f-25d0-4e90-8af3-3a476d949261) |

3. Using Center:

| Before | Options | After |
| --- | --- | --- |
| ![image](https://github.com/user-attachments/assets/3135e106-bb91-4898-b6ba-706fcc8835b5) | ![image](https://github.com/user-attachments/assets/58870cd8-517a-4105-a5fc-8bc05865d6da) | ![image](https://github.com/user-attachments/assets/94de9b05-23f2-46dc-809c-dcc567429984) |

***

## Grayscale

This option is fairly self-explanatory and takes no entry.  It converts the image to grayscale.

***

## Colorshift

This option shifts the hue of the color around a hue colorwheel, like the one below, using an angle from 0 to 360:
![image](https://github.com/user-attachments/assets/eab6cf56-b45f-47e1-bb0b-e2ca7bdb4a15)

Where this might get confusing is that the shift is a rotation around the wheel from the original color(s), not from 0.  So a number close to 0 or 360 will result in an image similar to the original, while a number between 40 and 320 will be a more pronounced change.

Examples:

| Original | Colorshift 30 | Colorshift 120 |
| --- | --- | --- |
| ![image](https://github.com/user-attachments/assets/57dbdf98-e252-4dd4-aa50-6c6d8b688eed) | ![image](https://github.com/user-attachments/assets/fef13dc8-3dff-4af9-bee8-761a7e822bd5) | ![image](https://github.com/user-attachments/assets/b8e67368-58f3-4623-81f9-72a0fdd205cd) |

***

## Fade

This option fades the edges of images.  I use this for logos/icons that have a sharp edge (where I can't find a good transparent image).

Example:

| Original | After (Fade level of 20) |
| --- | --- |
| ![image](https://github.com/user-attachments/assets/e1525001-fbcf-4bfb-a3d9-7a9111a3a25f) | ![image](https://github.com/user-attachments/assets/458f5025-7694-48ed-bcd7-2ffac18e3ffc) |

***

## Trim

This option can automatically remove any border from the image. There is a checkbox (default: checked) that will only remove the border if it is transparent. I use this to remove the transparent padding on a lot of logos that are downloaded.  If you have an image that has a solid color border around it, it will work for that as well, removing the border and leaving the rest of the image.

Examples: 

| Transparent | Transparent After | Solid | Solid After |
| --- | --- | --- | --- |
| ![pngegg](https://github.com/user-attachments/assets/bc4cf020-314a-4828-836e-0a07b367bd25) | ![pngegg-trim](https://github.com/user-attachments/assets/02231856-c87a-4e78-b58a-e831bae82769) | ![image](https://github.com/user-attachments/assets/1d84daa8-c2e3-4234-b43e-03b9cfae718b) | ![image](https://github.com/user-attachments/assets/0fa69c72-baf4-464f-bcc5-2afc54b0eec3) |

***

## Flip

This option will flip the image horizontally.  I typically use it for background images where there is more detail on the same side that my theme shows the game's logo.  This will flip the image, like looking at it in a mirror so if the image has text the text will be reversed.

Example:

| Before | After |
| --- | --- |
| ![image](https://github.com/user-attachments/assets/0a9f61c3-796b-4e09-b857-565e819077ca) | ![image](https://github.com/user-attachments/assets/f7d53589-64ff-4a32-963b-a04056cd5020) |