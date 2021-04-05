The following was being constructed while we still had a few images being used for the core interface to provide a simpler way of displaying the images, and to reduce the amount of knowledge required by the pages. This was not completed as we removed all images and switched to Material Design Icons instead. Just in case this is required in future, here is my work in progress code and intentions on how to complete it.

I intended to have a folder in assets for each potential theme - dark / light and the images would have the same names in those folders. 

interface ImageProps {
  name: string;
  theme: "dark" | "light";
}

function ShowImage (props : ImageProps) {
  const imageFileName = './../../../assets/' + props.theme + '/' + props.name;
  const logo = require(imageFileName);
  return (
    <View>
      <Text>{imageFileName}</Text>
      <Image source={logo} style={{ width: 48, height: 48 }} />
      {/* <Image source={imageFileName} style={{ width: 48, height: 48 }} /> */}
    </View>
  );
};

It turns out that the "require" command will only work at compile time, and doesn't work with dynamically provided items. As such the above did not work as desired. To work around this issue I intended to create a Dictionary or class to hold the names, paths, themes and actual image for all images being used and loading these all at compile time. The component would then query the dictionary/class based on the filename / theme and return the image at run time. If done right this could mean the images are only loaded once and you don't need the full relative path and theme logic in each code file.