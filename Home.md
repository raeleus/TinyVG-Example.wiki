# GDX-TinyVG

Vector art. It’s very much like a martial art, except that it involves graphics created from points, curves, and shapes. And it doesn’t involve smacking people in the face. Or Steven Segall sitting down menacingly in every other scene. Actually, it’s nothing like a martial art at all. What am I talking about here?

![segall_1 3 1](https://user-images.githubusercontent.com/12948924/163681151-695a0184-e4ff-4878-b963-caeb16dfb167.jpg)

Ahh yes, most of you are familiar with the SVG format as a way to save vector graphics from Illustrator, Inkscape, and the like. You also should know that libGDX famously does not have a way to render SVG files. That’s a shame because it solves the problem of scaling. When you scale up a raster or texture based image, you get some blurriness.

![image](https://user-images.githubusercontent.com/12948924/163683613-b169b716-9b5c-45e8-a9bf-012ed55bab2b.png)

That might not be a problem for the screen you’re developing from, but think about all the different types of screens and devices there are out there: 4K, 8K, Retina, hiDPI. The trend is for bigger screens AND higher resolutions on small ones.

![YouTube Thumbnail](https://user-images.githubusercontent.com/12948924/163681222-e79f1b42-7e49-42ff-9552-6820e11edc06.jpg)

Thankfully, we have a solution now. [TinyVG](https://tinyvg.tech/) is a new file format that is a great alternative to SVG. The files are smaller and the format is much simpler. I often find that SVG is unreliable in the various programs I use them in: sometimes lines don’t render, maybe the format is incompatible, it’s a crapshoot. Did you know that SVG is Turing Complete? How bizarre! Anyway, you can easily convert an SVG to TVG, then copy that into your project. We can thank Lyze from the libGDX Discord for creating [gdx-TinyVG](https://github.com/lyze237/gdx-TinyVG#gdx-tinyvg) to bring TVG rendering to libGDX. It’s a really slick lib built on top of ShapeDrawer.

## Assets

Let’s step through the entire process to get some vector art into our games. I’m accustomed to using Illustrator, and that’s what I’ll be using for my demonstration, but it’s quite costly with a monthly subscription fee. How shameful of Adobe, being a leader in the industry and leveraging that against us poor artists. Well, feel free to use alternatives like [InkScape](https://inkscape.org/) or [Affinity Designer](https://affinity.serif.com/en-us/designer/).

Let’s go ahead and draw a very basic illustration. With the brush tool, we can create a rather simple piggy in no time.

![pig](https://user-images.githubusercontent.com/12948924/163681622-305c46d6-2bce-49dd-aa18-d07027f14fc8.svg)

Keep in mind that sophisticated, complex drawings with many points are more expensive to render because every point, every polygon needs to be drawn one after the other every single frame. I give you this warning as a developer, but as an artist I really don’t want to be restricted by arbitrary technical limitations. With this in mind, I say go whole hog. Make your complex logo or character.

![logo](https://user-images.githubusercontent.com/12948924/163681666-316f2542-15d2-479a-92be-129961f15ba6.svg)

Though, you do still have to be mindful of the limitations of gdx-TinyVG. Lines of any kind render perfectly fine, however for colors it only supports flat, linear, and radial gradients with two control points only.

![gradient](https://user-images.githubusercontent.com/12948924/163681808-e02e6908-1d83-4985-95cc-8275cdd7a678.svg)

We’ll export these as SVG files because Illustrator does not have a TinyVG plugin yet. That’s fine. We’ll open up [Lyze’s web-based convertor](https://svg-to-tvg-server.fly.dev/) and upload these files. Perfection.

[assets.zip](https://github.com/raeleus/TinyVG-Example/files/8500199/assets.zip)

Copy these to the assets folder of our project.

## Implementing TinyVG

Now it’s just a matter of following the [setup guide](https://github.com/lyze237/gdx-TinyVG#installation) on the gdx-TinyVG page. The instructions mention setting up stencil in your configuration. I also suggest setting the number of samples as well. This provides anti-aliasing at a small performance cost. 2 is a conservative amount. Increase accordingly to taste.

```java
public class Lwjgl3Launcher {
	public static void main(String[] args) {
		createApplication();
	}

	private static Lwjgl3Application createApplication() {
		return new Lwjgl3Application(new Core(), getDefaultConfiguration());
	}

	private static Lwjgl3ApplicationConfiguration getDefaultConfiguration() {
		Lwjgl3ApplicationConfiguration configuration = new Lwjgl3ApplicationConfiguration();
		configuration.setTitle("tinyvgexample");
		configuration.useVsync(true);
		configuration.setForegroundFPS(Lwjgl3ApplicationConfiguration.getDisplayMode().refreshRate);
		configuration.setWindowedMode(640, 480);
		configuration.setWindowIcon("libgdx128.png", "libgdx64.png", "libgdx32.png", "libgdx16.png");
		//set stencils and samples
		configuration.setBackBufferConfig(8, 8, 8, 8, 16, 2, 2);
		return configuration;
	}
}
```

Scrolling up to the top of the GitHub page, we have an [example](https://github.com/lyze237/gdx-TinyVG#example) to follow. It's pretty simple to plug in our own images here and render them at various sizes. We can tint the color or set alpha values. Rotate the image. Note that rotations and scalings are made from the specified origin. We can even skew the image. This is enough for a basic game.

```java
@Override
public void render() {
	Gdx.gl.glClearColor(0.25f, 0.25f, 0.25f, 1);
	Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);
	
	viewport.apply();
	drawer.getBatch().setProjectionMatrix(viewport.getCamera().combined);
	
	drawer.setColor(1f, 0f, 0f, .5f);
	tvg.setRotation(45f);
	tvg.setScale(2f);
	tvg.centerOrigin();
	tvg.setShearX(.25f);
	
	drawer.getBatch().begin();
	tvg.draw(drawer);
	drawer.getBatch().end();
}
```

You can even plug it into an animation class.

[explosion.zip](https://github.com/raeleus/TinyVG-Example/files/8500291/explosion.zip)

```java
private TinyVGShapeDrawer drawer;
private Viewport viewport = new ScreenViewport();
private Animation<TinyVG> animation;
private float time;

@Override
public void create() {
	TinyVGAssetLoader assetLoader = new TinyVGAssetLoader();
	
	drawer = new TinyVGShapeDrawer(new SpriteBatch());
	Array<TinyVG> frames = new Array<>();
	for (int i = 1; i <= 22; i++) {
		frames.add(assetLoader.load("explosion (" + i + ").tvg"));
	}
	
	animation = new Animation<>(.05f, frames);
	animation.setPlayMode(PlayMode.LOOP);
}

@Override
public void render() {
	Gdx.gl.glClearColor(0.25f, 0.25f, 0.25f, 1);
	Gdx.gl.glClear(GL20.GL_COLOR_BUFFER_BIT);
	
	viewport.apply();
	drawer.getBatch().setProjectionMatrix(viewport.getCamera().combined);
	
	time += Gdx.graphics.getDeltaTime();
	
	drawer.getBatch().begin();
	animation.getKeyFrame(time).draw(drawer);
	drawer.getBatch().end();
}
```

![lightning](https://user-images.githubusercontent.com/12948924/163683387-df7aee86-d5f2-40e7-a05e-a867786dbdb3.gif)

Remember that I said TinyVG rendering is expensive? Yes, it’s going to cost you a draw call for every line you render. Not just every image. Every. Line. That is definitely going to add up. You can limit some of the cost by disabling clip based on tvg size.

```java
tvg.setClipBasedOnTVGSize(false);
```

That may work for you, but depending on how your TinyVG was constructed, that may result in weird graphical errors. And the bottom line is it will never be as fast as just drawing basic texture regions. I don’t think that’s a huge issue though. It’s a toolbox. Choose the best tool for the job. For a simple frame by frame animation, I would use Sprite and Animation. For complicated animations with skins, tracks, and events I would use Spine. For basic UI elements, TenPatch. For logos and title images I would use a TinyVG. Menus don’t really have a lot of pressure to have high framerates.

![toolbox](https://user-images.githubusercontent.com/12948924/163683527-7e4a5232-1ca3-441e-9a5a-34a08e1e0e28.gif)

## Scene2D

So, to implement TinyVG in your Scene2D UI menus, you’ll need to use the TinyVGDrawable. Constructing one is very simple. Just make your TinyVG instance and pass in the ShapeDrawer. You can now use this Drawable in any sort of widget you want. Place it in an Image class if it’s a logo.

```java
@Override
public void create() {
    spriteBatch = new SpriteBatch();
    viewport = new ScreenViewport();
    drawer = new TinyVGShapeDrawer(spriteBatch);
    stage = new Stage(viewport, spriteBatch);
    
    Gdx.input.setInputProcessor(stage);
    Table root = new Table();
    root.setFillParent(true);
    stage.addActor(root);
    
    TinyVGAssetLoader assetLoader = new TinyVGAssetLoader();
    tvg = assetLoader.load("logo.tvg");
    TinyVGDrawable drawable = new TinyVGDrawable(tvg, drawer);
    Image image = new Image(drawable);
    image.setScaling(Scaling.fit);
    root.add(image).grow();
}
```

You can make it a background for a table.

```java
@Override
public void create() {
	spriteBatch = new SpriteBatch();
	viewport = new ScreenViewport();
	drawer = new TinyVGShapeDrawer(spriteBatch);
	stage = new Stage(viewport, spriteBatch);
	
	Gdx.input.setInputProcessor(stage);
	Table root = new Table();
	root.setFillParent(true);
	stage.addActor(root);
	
	TinyVGAssetLoader assetLoader = new TinyVGAssetLoader();
	tvg = assetLoader.load("pig.tvg");
	TinyVGDrawable drawable = new TinyVGDrawable(tvg, drawer);
	
	Table table = new Table();
	table.setBackground(drawable);
	root.add(table).size(300);
}
```

Or use it in any number of crazy ways.

```java
@Override
public void create() {
	spriteBatch = new SpriteBatch();
	viewport = new ScreenViewport();
	drawer = new TinyVGShapeDrawer(spriteBatch);
	stage = new Stage(viewport, spriteBatch);
	
	Gdx.input.setInputProcessor(stage);
	Table root = new Table();
	root.setFillParent(true);
	stage.addActor(root);
	
	TinyVGAssetLoader assetLoader = new TinyVGAssetLoader();
	tvg = assetLoader.load("pig.tvg");
	TinyVGDrawable drawable = new TinyVGDrawable(tvg, drawer);
	
	sound = Gdx.audio.newSound(Gdx.files.internal("squeal.mp3"));
	ImageButtonStyle style = new ImageButtonStyle();
	style.imageUp = drawable;
	style.pressedOffsetY = -5;
	ImageButton button = new ImageButton(style);
	root.add(button).size(200);
	button.addListener(new ChangeListener() {
		@Override
		public void changed(ChangeEvent event, Actor actor) {
			sound.play();
		}
	});
}
```

To ease your implementation of using TinyVGDrawable, I have integrated TinyVG into [Skin Composer](https://github.com/raeleus/skin-composer#readme). So, you would open your project, go to Project >> Drawables. Drag and drop a TVG file onto the window or go to Add >> Image File and select it from there. You can change some minor settings by clicking the plus button and choosing settings. But that’s it. You can use these with styles like any other sort of drawable.

![skin composer_1 42 1](https://user-images.githubusercontent.com/12948924/163684100-6867f7a2-e914-4a59-82b0-5ca40a340879.jpg)

To use the resulting skin in your game, that is another matter. By reviewing the Skin Composer wiki, you’ll find the [custom Skin loader](https://github.com/raeleus/skin-composer/wiki/TinyVG) necessary to process TinyVG files. Copy paste and changing a couple names is usually enough.

## Convert to TextureRegion.

So, I still haven’t convinced you to switch over to TinyVG ehh? You’re already squeezing out as much horsepower from libGDX as you can and you can’t afford to spare even a few frames per second. I get it. I’m right there with you. So, there’s another way to approach the use of this lib. Take the TinyVG and render it to a FrameBuffer. This way you have the advantage of infinitely scalable graphics and the speed of basic Textures. See the TinyVGIO class and use toTextureRegion as you see fit. The overloaded method that takes a number for supersamplingPasses controls the amount of anti-aliasing in the resulting image. Use this as you wish in your game.

```java
textureRegion = TinyVGIO.toTextureRegion(tvg, drawer, 4);
```

Similar classes have also been created for use with Scene2D as well. TinyVGRegionDrawable is the associated class that you will use. It works just like before, but you must manually call update to re-render the backing texture region so it won’t look stretched when you resize a widget. And you can’t just call update every single frame because that will slow your game down to a crawl. You have to be smart and only update when layout is called on your widget.

```java
@Override
public void create() {
	spriteBatch = new SpriteBatch();
	viewport = new ScreenViewport();
	drawer = new TinyVGShapeDrawer(spriteBatch);
	stage = new Stage(viewport, spriteBatch);
	
	Gdx.input.setInputProcessor(stage);
	Table root = new Table();
	root.setFillParent(true);
	stage.addActor(root);
	
	TinyVGAssetLoader assetLoader = new TinyVGAssetLoader();
	tvg = assetLoader.load("pig.tvg");
	TinyVGRegionDrawable drawable = new TinyVGRegionDrawable(tvg, drawer, 4);
	
	Image image = new Image(drawable);
	image.setScaling(Scaling.fit);
	root.add(image).grow();
	drawable.update(100, 100);
}
```

If that’s too much for you to track, there is a special Image class called TinyVGRegionImage that will handle it all for you. You pass in the same parameters as before and use it just like a regular Image, but it will automatically resize when necessary. You still have to use this in a smart way though. Users that resize windows will experience an incredible slow down. That’s because the Image is being asked to layout every single frame while the mouse is dragging the window to be larger. Either turn off autoRedrawing or simply use TinyVGRegionImage in a parent that doesn’t resize.

```java
@Override
public void create() {
	spriteBatch = new SpriteBatch();
	viewport = new ScreenViewport();
	drawer = new TinyVGShapeDrawer(spriteBatch);
	stage = new Stage(viewport, spriteBatch);
	
	Gdx.input.setInputProcessor(stage);
	Table root = new Table();
	root.setFillParent(true);
	stage.addActor(root);
	
	TinyVGAssetLoader assetLoader = new TinyVGAssetLoader();
	tvg = assetLoader.load("pig.tvg");
	TinyVGRegionImage image = new TinyVGRegionImage(tvg, drawer, 4);
	root.add(image).grow();
}
```

That’s all I have for TinyVG. I’m really grateful to Lyze and the rest of the libGDX community for continuing to improve this framework in truly valuable ways. Stay tuned for other developments in the third party scene.