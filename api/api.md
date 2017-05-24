## Modules

<dl>
<dt><a href="#module_Animation">Animation</a></dt>
<dd><p>Mizar is able to create different types of animation on a globe :</p>
<ul>
    <li><a href="#module_Animation.InertiaAnimation">InertiaAnimation</a>: Animation simulating inertia for camera navigation</li>
    <li><a href="#module_Animation.InterpolatedAnimation">InterpolatedAnimation</a> : Generic animation to interpolate arbitrary values</li>
    <li><a href="#module_Animation.PathAnimation">PathAnimation</a> : Animation defined with a path</li>
    <li><a href="#module_Animation.SegmentedAnimation">SegmentedAnimation</a> : Animation defined with segments</li>
</ul>

<p>In addition to the classes, a <a href="#module_Animation.AnimationFactory">factory</a> is available to help for creating
animation. Once the animation is created, the client can handle it by the use of its <a href="#Animation">interface</a>.</p>
</dd>
<dt><a href="#module_Context">Context</a></dt>
<dd><p>Mizar is able to handle different types of context.</p>
<p><p>
A context is a concept that brings together :</p>
<p><ul>
    <li>a webGL <a href="#AbstractGlobe">globe</a></li>
    <li>a <a href="#AbstractCrs">coordinate reference system</a></li>
    <li>a <a href="#AbstractNavigation">navigation</a></li>
</ul></p>
<table border="1">
    <tr>
        <td><img src="../doc/images/nav_astro.png" width="200px"/></td>
        <td><a href="#module_Context.SkyContext">SkyContext</a></td>
        <td>A context representing a sky</td>
    </tr>
    <tr>
        <td><img src="../doc/images/nav_planet.png" width="200px"/></td>
        <td><a href="#module_Context.PlanetContext">PlanetContext</a></td>
        <td>A context representing a planet</td>
    </tr>
</table>

<p>The context is automatically instantiated by the method createContext from <a href="#Mizar">Mizar</a>.
<br/>
In addition to the classes, a <a href="#module_Context.ContextFactory">factory</a> and a <a href="ContextManager">context manager</a>
are availables to help for creating context. Once the context is created, the client can handle it by the use of its
<a href="#Context">interface</a>.</p>
</dd>
<dt><a href="#module_Crs">Crs</a></dt>
<dd><p>A coordinate reference system is a coordinate system that is related to an object
by a <a href="#module_Crs.Geoide">geodetic datum</a>.
Mizar currently supports the following coordinates reference systems :</p>
<p><table border="1">
    <tr>
        <td><img src="../doc/images/equatorial.png" width="200px"/></td>
        <td><a href="#module_Crs.EquatorialCrs">EquatorialCrs</a></td>
        <td>Provides an equatorial coordinate reference system</td>
    </tr>
    <tr>
        <td><img src="../doc/images/galactic.png" width="200px"/></td>
        <td><a href="#module_Crs.GalacticCrs">GalacticCrs</a></td>
        <td>Provides a galactic coordinate reference system</td>
    </tr>
    <tr>
        <td></td>
        <td><a href="#module_Crs.Mars2000Crs">Mars2000Crs</a></td>
        <td>Provides a coordinate reference system base on the Mars geoide</td>
    </tr>
    <tr>
        <td><img src="../doc/images/earth.jpg" width="200px"/></td>
        <td><a href="#module_Crs.WGS84Crs">WGS84Crs</a></td>
        <td>Provides a coordinate reference system base on the Earth geoide</td>
    </tr>
    <tr>
        <td></td>
        <td><a href="#module_Crs.ProjectedCrs">ProjectedCrs</a></td>
        <td>Provides a projected coordinate reference system on a map</td>
    </tr>
</table>
<br/>
In addition to the classes, a <a href="#module_Crs.CoordinateSystemFactory">factory</a> is available to help for creating
coordinate reference system. Once the coordinate reference system is created, the client can handle it by the use of its
<a href="#Crs">interface</a>.</p>
</dd>
<dt><a href="#module_Globe">Globe</a></dt>
<dd><p>Provides classes for handling a globe.</p>
<p><p>
The different possible globes in MIZAR are :</p>
<p><ul>
    <li>a sky</li>
    <li>a planet</li>
</ul></p>
<p><p>
A sky is a globe where the camera is located in it whereas the planet is a globe where the camera
is located outside.
<br/>
In addition to the classes, a <a href="#module_Globe.GlobeFactory">factory</a> is available to help for creating globe.
Once the globe is created, the client can handle it by the use of its <a href="#Globe">interface</a>.</p>
</dd>
<dt><a href="#module_Layer">Layer</a></dt>
<dd><p>A layer is an information that can be superimposed on another information.
<img src="../doc/images/gis_layers.gif">
It exists different natures of layer,
which are listed as below :</p>
<p><ul>
    <li><a href="#module_Layer.AtmosphereLayer">AtmosphereLayer</a> : A layer to create an atmosphere on a planet.</li>
    <li><a href="#module_Layer.BingLayer">BingLayer</a>: The Microsoft service proving a WMTS server.</li>
    <li><a href="#module_Layer.CoordinateGridLayer">CoordinateGridLayer</a> : A layer to create a grid on the sky</li>
    <li><a href="#module_Layer.GeoJsonLayer">GeoJSONLayer</a> : A layer to add a GeoJSON on the globe</li>
    <li><a href="#module_Layer.GroundOverlayLayer">GroundOverlayLayer</a> : A layer to draw an image overlay draped onto the terrain</li>
    <li><a href="#module_Layer.HipsCatLayer">HipsCatLayer</a> : A layer to draw a HIPS catalogue</li>
    <li><a href="#module_Layer.HipsFitsLayer">HipsFitsLayer</a> : A layer to draw an Hips Fits</li>
    <li><a href="#module_Layer.HipsGraphicLayer">HipsGraphicLayer</a> : A layer to draw a Hips JPEG/PNG</li>
    <li><a href="#module_Layer.MocLayer">MocLayer</a> : A layer to draw a multi-order-coverage index</li>
    <li><a href="#module_Layer.OpenSearchLayer">OpenSearchLayer</a> : A layer to draw the result from an open search service</li>
    <li><a href="#module_Layer.OSMLayer">OSMLayer</a> : A layer to display data coming from OpenStreetMap server</li>
    <li><a href="#module_Layer.PlanetLayer">PlanetLayer</a> : A layer to save all layers of a planet</li>
    <li><a href="#module_Layer.TileWireframeLayer">TileWireframeLayer</a> : A layer to draw a grid on the planet</li>
    <li><a href="#module_Layer.VectorLayer">VectorLayer</a> : A layer to draw a vector</li>
    <li><a href="#module_Layer.WCSElevationLayer">WCSElevationLayer</a> : A layer to draw the elevation</li>
    <li><a href="#module_Layer.WMSElevationLayer">WMSElevationLayer</a> : A layer to draw the elevation</li>
    <li><a href="#module_Layer.WMSLayer">WMSLayer</a> : A layer to draw images coming from the WMS server</li>
    <li><a href="#module_Layer.WMTSLayer">WMTSLayer</a> : A layer to draw predefined tiles coming from a WMTS server</li>
</ul>
<br/>
In addition to the classes, a <a href="#module_Layer.LayerFactory">factory</a> is available to help for creating layer.
Once the layer is created, the client can handle it by the use of its <a href="#Layer">interface</a>.</p>
</dd>
<dt><a href="#module_Navigation">Navigation</a></dt>
<dd><p>Mizar owns different types of navigation to control the camera on the WebGL scene.</p>
<table border="1">
    <tr>
        <td><img src="../doc/images/nav_astro.png" width="200px"/></td>
        <td><a href="#module_Navigation.AstroNavigation">AstroNavigation</a></td>
        <td>Provides a camera located at the center of the scene. The camera is inside the globe.
        It is used to view the sky</td>
    </tr>
    <tr>
        <td><img src="../doc/images/nav_planet.png" width="200px"/></td>
        <td><a href="#module_Navigation.PlanetNavigation">PlanetNavigation</a></td>
        <td>Provides a camera, located outside the globe and looking at the globe. It is used to view a planet</td>
    </tr>
    <tr>
        <td><img src="../doc/images/nav_flat.png" width="200px"/></td>
        <td><a href="#module_Navigation.FlatNavigation">FlatNavigation</a></td>
        <td>Provides a camera to navigate on a 2D map - Only available in a Planet context</td>
    </tr>
</table>

<p>The camera is automatically instantiated by the context <a href="#AbstractContext">AbstractContext</a>, which is created by client.
Usually, the navigation is in 3D (AstroNavigation or PlanetNavigation). However, in a particular case, when
the client selects a  <a href="#module_Crs.CoordinateSystemFactory">Coordinate Reference System</a> with a
<a href="#module_Crs.ProjectedCrs">projection</a>, the <a href="#module_Navigation.FlatNavigation">FlatNavigation</a> is selected.<br/></p>
<p>Then the client can control the navigation by its <a href="#Navigation">interface</a></p>
<p><p><p>
In addition, the navigation is controlled by the user with the help of devices : keyboard, touch, mouse.
When creating the Mizar instance, the user can define a list of supported devices to be able to control the
navigation by these devices. By default, the <a href="#module_Navigation.MouseNavigationHandler">MouseNavigationHandler</a>
and <a href="#module_Navigation.KeyboardNavigationHandler">KeyboardNavigationHandler</a> are set up.
When the parameter <i>isMobile</i> is set to true in <a href="#Mizar">Mizar</a> options, then the
<a href="#module_Navigation.TouchNavigationHandler">TouchNavigationHandler</a> is set up</p>
<p></dd>
<dt><a href="#module_Projection">Projection</a></dt>
<dd><p>Mizar owns different types of projection, which is used to represent a planet on a 2D map.</p>
<table border="1">
    <tr>
        <td><img src="../doc/images/aitoff.png" width="200px"/></td>
        <td><a href="#module_Projection.AitoffProjection">AitoffProjection</a></td>
        <td>Provides a AITOFF projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/august.png" width="200px"/></td>
        <td><a href="#module_Projection.AugustProjection">AugustProjection</a></td>
        <td>Provides an august projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/azimuth.png" width="200px"/></td>
        <td><a href="#module_Projection.AzimuthProjection">AzimuthProjection</a></td>
        <td>Provides an azimuth projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/mercator.png" width="200px"/></td>
        <td><a href="#module_Projection.MercatorProjection">MercatorProjection</a></td>
        <td>Provides a mercator projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/mollweide.png" width="200px"/></td>
        <td><a href="#module_Projection.MollweideProjection">MollweideProjection</a></td>
        <td>Provides a mollweide projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/platecarré.png" width="200px"/></td>
        <td><a href="#module_Projection.PlateProjection">PlateProjection</a></td>
        <td>Provides a plate carrée projection</td>
    </tr>
</table>

<p>The projection is automatically instantiated by the <a href="#module_Crs.ProjectedCrs">ProjectedCrs</a> class.</p>
</dd>
<dt><a href="#module_Provider">Provider</a></dt>
<dd><p>Provider</p>
</dd>
<dt><a href="#module_ReverseNameResolver">ReverseNameResolver</a></dt>
<dd><p>Reverse Name resolver module : API allowing to retrieve information from a geo picking</p>
</dd>
<dt><a href="#module_NameResolver">NameResolver</a></dt>
<dd><p>Name resolver module : API allowing to search object name and zoom to it</p>
</dd>
</dl>

## Classes

<dl>
<dt><a href="#Mizar">Mizar</a></dt>
<dd><p>Creates an instance of the Mizar API.</p>
</dd>
<dt><a href="#Mizar">Mizar</a></dt>
<dd><p>Creates an instance of the Mizar API.</p>
</dd>
<dt><a href="#AbstractAnimation">AbstractAnimation</a></dt>
<dd><p>AbstractAnimation is an abstract class for all animation contexts which allow
an application to create an animation of the camera around the globe.</p>
</dd>
<dt><a href="#AbstractContext">AbstractContext</a></dt>
<dd><p>The active context object can normally be obtained from the <a href="module:Context.ContextManager">ContextManager</a>
class of the Mizar instance.<br/>
A context is the main webGL object that contains its own coordinate reference system,
its own data, its own navigation and its own GUI.<br/>
Client implementations should not normally instantiate this class directly.</p>
</dd>
<dt><a href="#AbstractCrs">AbstractCrs</a></dt>
<dd><p>Creates an coordinate reference system for a globe and data.</p>
<p>A coordinate reference system is a coordinate system that is related to an object
by a <a href="Geoide">geodetic datum</a>.</p>
<p>A coordinate system is a set of mathematical rules for specifying how coordinates are to be assigned to points</p>
</dd>
<dt><a href="#AbstractGlobe">AbstractGlobe</a></dt>
<dd><p>Creates a sky or a planet with it own coordinate reference system and renders the globe.
According to its coordinate reference system, the globe can be projected on a map.<br/>
Client implementations should not normally instantiate this class directly.</p>
</dd>
<dt><a href="#AbstractTracker">AbstractTracker</a></dt>
<dd><p>Abstract class for tracker (position, elevation...)</p>
</dd>
<dt><a href="#ElevationTracker">ElevationTracker</a> ⇐ <code><a href="#AbstractTracker">AbstractTracker</a></code></dt>
<dd><p>ElevationTracker context constructor</p>
</dd>
<dt><a href="#PositionTracker">PositionTracker</a> ⇐ <code><a href="#AbstractTracker">AbstractTracker</a></code></dt>
<dd><p>PositionTracker constructor</p>
</dd>
<dt><a href="#AbstractHipsLayer">AbstractHipsLayer</a> ⇐ <code><a href="#AbstractRasterLayer">AbstractRasterLayer</a></code></dt>
<dd><p>Abstract class for HIPS</p>
</dd>
<dt><a href="#AbstractLayer">AbstractLayer</a> ⇐ <code><a href="#Event">Event</a></code></dt>
<dd><p>Abstract class for creating layer.</p>
</dd>
<dt><a href="#AbstractRasterLayer">AbstractRasterLayer</a> ⇐ <code><a href="#AbstractLayer">AbstractLayer</a></code></dt>
<dd><p>Base class for raster layer</p>
</dd>
<dt><a href="#HipsMetadata">HipsMetadata</a></dt>
<dd><p>Hips data model</p>
</dd>
<dt><a href="#OSData">OSData</a></dt>
<dd><p>OpenSearch renderable</p>
</dd>
<dt><a href="#AbstractNavigation">AbstractNavigation</a> ⇐ <code><a href="#Event">Event</a></code></dt>
<dd><p>The active navigation object can normally be obtained from the <a href="Mizar#getNavigation">Mizar#getNavigation</a> method of the Mizar instance.
Client implementations should not normally instantiate this class directly.</p>
</dd>
<dt><a href="#KMLParser constructor">KMLParser constructor</a></dt>
<dd></dd>
<dt><a href="#ParserFactory">ParserFactory</a></dt>
<dd><p>Parser Factory</p>
</dd>
<dt><a href="#AbstractProjection">AbstractProjection</a></dt>
<dd><p>Abstract class for projections.
A map projection is one of many methods used to represent the 3-dimensional surface of the earth or other round body
on a 2-dimensional plane in cartography. The creation of a map projection involves two steps :</p>
<ul>
    <li>selection of a model for the shape of the body (choosing between a sphere or ellipsoid),</li>
    <li>transform planetographic coordinates to plane coordinates.</li>
</ul></dd>
<dt><a href="#BatchRenderable">BatchRenderable</a></dt>
<dd><p>Base renderable</p>
</dd>
<dt><a href="#BoundingBox">BoundingBox</a></dt>
<dd><p>Bounding Box</p>
</dd>
<dt><a href="#Bucket">Bucket</a></dt>
<dd><p>Bucket constructor for ConvexPolygonRenderer</p>
</dd>
<dt><a href="#Renderable">Renderable</a></dt>
<dd><p>Renderable constructor
            Attach to a bucket</p>
</dd>
<dt><a href="#ConvexPolygonRenderer">ConvexPolygonRenderer</a> ⇐ <code><a href="#VectorRenderer">VectorRenderer</a></code></dt>
<dd><p>ConvexPolygonRenderer  constructor</p>
</dd>
<dt><a href="#DynamicImage">DynamicImage</a></dt>
<dd><p>DynamicImage constructor</p>
</dd>
<dt><a href="#FeatureOverlayManager">FeatureOverlayManager</a></dt>
<dd><p>FeatureOverlayManager constructor</p>
</dd>
<dt><a href="#FeatureStyle">FeatureStyle</a></dt>
<dd><p>The style to display a Feature</p>
</dd>
<dt><a href="#Plane">Plane</a></dt>
<dd><p>Plane constructor</p>
</dd>
<dt><a href="#Frustum">Frustum</a></dt>
<dd><p>Frustum constructor</p>
</dd>
<dt><a href="#GeoBound">GeoBound</a></dt>
<dd><p>Geo Bound</p>
</dd>
<dt><a href="#GroundOverlayRenderer">GroundOverlayRenderer</a></dt>
<dd><p>GroundOverlayRenderer constructor</p>
</dd>
<dt><a href="#LineRenderer">LineRenderer</a></dt>
<dd><p>Basic renderer to animate lines with gradient color texture</p>
</dd>
<dt><a href="#LineRenderable">LineRenderable</a> ⇐ <code><a href="#BatchRenderable">BatchRenderable</a></code></dt>
<dd><p>Renderable constructor for Line</p>
</dd>
<dt><a href="#LineBucket">LineBucket</a></dt>
<dd><p>Bucket constructor for LineRenderer</p>
</dd>
<dt><a href="#LineRenderer">LineRenderer</a> ⇐ <code>TiledVectorRenderable</code></dt>
<dd><p>LineStringRenderable manages lineString data to be rendered on a tile.</p>
</dd>
<dt><a href="#LineStringRenderer">LineStringRenderer</a> ⇐ <code>TiledVectorRenderer</code></dt>
<dd><p>LineStringRenderer manages lineString data to be rendered on a tile.</p>
</dd>
<dt><a href="#LineStringBucket">LineStringBucket</a></dt>
<dd><p>Bucket constructor for LineStringRenderer</p>
</dd>
<dt><a href="#PlanetPolygonRenderable">PlanetPolygonRenderable</a> ⇐ <code>TiledVectorRenderable</code></dt>
<dd><p>PlanetPolygonRenderable constructor</p>
</dd>
<dt><a href="#PlanetPolygonRenderer">PlanetPolygonRenderer</a> ⇐ <code>TiledVectorRenderer</code></dt>
<dd><p>PlanetPolygonRenderer constructor</p>
</dd>
<dt><a href="#PlanetPolygonBucket">PlanetPolygonBucket</a> ⇐ <code>TiledVectorRenderer</code></dt>
<dd><p>Bucket constructor for PlanetPolygonRenderer</p>
</dd>
<dt><a href="#PointRenderer">PointRenderer</a> ⇐ <code><a href="#VectorRenderer">VectorRenderer</a></code></dt>
<dd><p>POI Renderer constructor</p>
</dd>
<dt><a href="#PointRenderable">PointRenderable</a></dt>
<dd><p>Renderable constructor for Point</p>
</dd>
<dt><a href="#PointBucket">PointBucket</a></dt>
<dd><p>Bucket constructor for PointRenderer</p>
</dd>
<dt><a href="#PointSpriteRenderer">PointSpriteRenderer</a> ⇐ <code><a href="#VectorRenderer">VectorRenderer</a></code></dt>
<dd><p>PointSpriteRenderer constructor</p>
</dd>
<dt><a href="#Renderable">Renderable</a></dt>
<dd><p>Renderable constructor for PointSprite</p>
</dd>
<dt><a href="#Bucket">Bucket</a></dt>
<dd><p>Bucket constructor for PointSpriteRenderer</p>
</dd>
<dt><a href="#PolygonRenderable">PolygonRenderable</a> ⇐ <code>TiledVectorRenderable</code></dt>
<dd><p>PolygonRenderable constructor</p>
</dd>
<dt><a href="#PointSet">PointSet</a></dt>
<dd><p>PointSet constructor</p>
</dd>
<dt><a href="#PolygonRenderer">PolygonRenderer</a> ⇐ <code>TiledVectorRenderer</code></dt>
<dd><p>PolygonRenderer constructor</p>
</dd>
<dt><a href="#PolygonBucket">PolygonBucket</a></dt>
<dd><p>PolygonBucket constructor</p>
</dd>
<dt><a href="#PolygonRenderer">PolygonRenderer</a> ⇐ <code><a href="#VectorRenderer">VectorRenderer</a></code></dt>
<dd><p>Basic renderer for polygon</p>
</dd>
<dt><a href="#PolygonRenderable">PolygonRenderable</a> ⇐ <code><a href="#BatchRenderable">BatchRenderable</a></code></dt>
<dd><p>Renderable constructor for Polygon</p>
</dd>
<dt><a href="#PolygonBucket">PolygonBucket</a></dt>
<dd><p>Bucket constructor for PolygonRenderer</p>
</dd>
<dt><a href="#Program">Program</a></dt>
<dd><p>Program constructor</p>
</dd>
<dt><a href="#RasterOverlayRenderer">RasterOverlayRenderer</a></dt>
<dd><p>RasterOverlayRenderer constructor</p>
</dd>
<dt><a href="#RasterOverlayRenderable">RasterOverlayRenderable</a></dt>
<dd><p>Create a renderable for the overlay.
    There is one renderable per overlay and per tile.</p>
</dd>
<dt><a href="#Bucket">Bucket</a></dt>
<dd><p>Bucket constructor for RasterOverlay</p>
</dd>
<dt><a href="#Ray">Ray</a></dt>
<dd><p>Ray constructor</p>
</dd>
<dt><a href="#RenderContext">RenderContext</a></dt>
<dd><p>RenderContext constructor</p>
</dd>
<dt><a href="#RendererTileData">RendererTileData</a></dt>
<dd><p>RendererTileData constructor
    Contains a list of renderables for the tiles</p>
</dd>
<dt><a href="#StencilPolygonRenderer">StencilPolygonRenderer</a></dt>
<dd><p>Basic renderer for polygon</p>
</dd>
<dt><a href="#PolygonRenderable">PolygonRenderable</a></dt>
<dd><p>Renderable constructor for Polygon</p>
</dd>
<dt><a href="#PolygonBucket">PolygonBucket</a></dt>
<dd><p>Bucket constructor for PolygonRenderer</p>
</dd>
<dt><a href="#VectorRenderer">VectorRenderer</a></dt>
<dd><p>VectorRenderer constructor</p>
</dd>
<dt><a href="#VectorRendererManager">VectorRendererManager</a></dt>
<dd><p>VectorRendererManager constructor</p>
</dd>
<dt><a href="#MatrixArray">MatrixArray</a></dt>
<dd><p>System-specific optimal array type</p>
</dd>
<dt><a href="#vec3">vec3</a></dt>
<dd><p>3 Dimensional Vector</p>
</dd>
<dt><a href="#mat3">mat3</a></dt>
<dd><p>3x3 Matrix</p>
</dd>
<dt><a href="#mat4">mat4</a></dt>
<dd><p>4x4 Matrix</p>
</dd>
<dt><a href="#quat4">quat4</a></dt>
<dd></dd>
<dt><a href="#AbstractNameResolverer">AbstractNameResolverer</a></dt>
<dd><p>Abstract Wrapper constructor</p>
</dd>
<dt><a href="#init">init</a></dt>
<dd></dd>
<dt><a href="#Tile constructor">Tile constructor</a></dt>
<dd></dd>
<dt><a href="#GeoTiling constructor">GeoTiling constructor</a></dt>
<dd></dd>
<dt><a href="#HEALPixTiling">HEALPixTiling</a></dt>
<dd></dd>
<dt><a href="#Tile constructor">Tile constructor</a></dt>
<dd></dd>
<dt><a href="#Mesh constructor">Mesh constructor</a></dt>
<dd></dd>
<dt><a href="#Tile">Tile</a></dt>
<dd></dd>
<dt><a href="#TileIndexBuffer
     TileIndexBuffer">TileIndexBuffer
     TileIndexBuffer</a></dt>
<dd></dd>
<dt><a href="#TileManager constructor

         Take in parameters its parent _ can be a globe or a sky">TileManager constructor

         Take in parameters its parent : can be a globe or a sky</a></dt>
<dd></dd>
<dt><a href="#TilePool constructor">TilePool constructor</a></dt>
<dd></dd>
<dt><a href="#TileRequest constructor">TileRequest constructor</a></dt>
<dd></dd>
<dt><a href="#TiledVectorRenderable constructor">TiledVectorRenderable constructor</a></dt>
<dd></dd>
<dt><a href="#TiledVectorRenderer constructor">TiledVectorRenderer constructor</a></dt>
<dd></dd>
<dt><a href="#AttributionHandler">AttributionHandler</a></dt>
<dd><p>Manage the attributions</p>
</dd>
<dt><a href="#Event">Event</a></dt>
<dd><p>A light-weight event object.</p>
</dd>
<dt><a href="#ImageRequest constructor">ImageRequest constructor</a></dt>
<dd></dd>
<dt><a href="#Long">Long</a></dt>
<dd><p>Long class for only unsigned integers
 Constructs a 64-bit two&#39;s-complement integer, given its low and high 32-bit
 values as <em>signed</em> integers.  See the from* functions below for more
 convenient ways of constructing Longs.</p>
<p> The internal representation of a long is the two given signed, 32-bit values.
 We use 32-bit pieces because these are the size of integers on which
 Javascript performs bit-operations.  For operations like addition and
 multiplication, we split each number into 16-bit pieces, which can easily be
 multiplied within Javascript&#39;s floating-point representation without overflow
 or change in sign.</p>
<p> In the algorithms below, we frequently reduce the negative case to the
 positive case by negating the input(s) and then post-processing the result.
 Note that we must ALWAYS check specially whether those values are MIN_VALUE
 (-2^63) because -MIN_VALUE == MIN_VALUE (since 2^63 cannot be represented as
 a positive number, it overflows back into a negative).  Not handling this
case would often result in infinite recursion.</p>
</dd>
<dt><a href="#Stats">Stats</a></dt>
<dd><p>Display some rendering statistics in a HTML element</p>
</dd>
</dl>

## Objects

<dl>
<dt><a href="#GENERAL_WAVELENGTH">GENERAL_WAVELENGTH</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#HIPS_FRAME">HIPS_FRAME</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#HIPS_TILE_FORMAT">HIPS_TILE_FORMAT</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#SAMPLING">SAMPLING</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#PIXEL_OVERLAY">PIXEL_OVERLAY</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#SKY_VAL">SKY_VAL</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#DATA_PRODUCT_TYPE">DATA_PRODUCT_TYPE</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#SUB_TYPE_DATA">SUB_TYPE_DATA</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#HIPS_METADATA">HIPS_METADATA</a> : <code>object</code></dt>
<dd><p>Hips data model
Mandatory, description, isMultiple, default value, distinctvalue, isArray</p>
</dd>
<dt><a href="#ANIMATION">ANIMATION</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#CONTEXT">CONTEXT</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#GLOBE">GLOBE</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#LAYER">LAYER</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#GEOMETRY">GEOMETRY</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#PROJECTION">PROJECTION</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#CRS">CRS</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#NAVIGATION">NAVIGATION</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#SERVICE">SERVICE</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#HANDLER">HANDLER</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#PROVIDER">PROVIDER</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#MappingCrsHips2Mizar">MappingCrsHips2Mizar</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#UTILITY">UTILITY</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#ANIMATION_STATUS">ANIMATION_STATUS</a> : <code>object</code></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#failCallback">failCallback()</a></dt>
<dd></dd>
<dt><a href="#handleFeatureCollection">handleFeatureCollection(gwLayer, featureCollection)</a></dt>
<dd><p>Handles feature collection
   Recompute geometry from equatorial coordinates to geo for each feature
   Handle feature services
   Add gid</p>
</dd>
<dt><a href="#addCustomColormap">addCustomColormap(name, colors)</a></dt>
<dd><p>Create custom colormap with equidistant intervals</p>
</dd>
<dt><a href="#generateColormap">generateColormap()</a></dt>
<dd><p>Generate colormap</p>
</dd>
<dt><a href="#sendRequest">sendRequest(geoPick, options)</a></dt>
<dd><p>Send request to reverse name resolver service for the given gepoint</p>
</dd>
<dt><a href="#setContext">setContext()</a></dt>
<dd><p>Set new context</p>
</dd>
<dt><a href="#init">init(m, configuration)</a></dt>
<dd><p>Initialize ImageManagerCore</p>
</dd>
<dt><a href="#hideImage">hideImage(featureData)</a></dt>
<dd><p>Hide image</p>
</dd>
<dt><a href="#showImage">showImage(featureData)</a></dt>
<dd><p>Show image</p>
</dd>
<dt><a href="#removeImage">removeImage(featureData)</a></dt>
<dd><p>Remove image from renderer</p>
</dd>
<dt><a href="#addImage">addImage(featureData)</a></dt>
<dd><p>Start download of texture</p>
</dd>
<dt><a href="#init">init(options)</a></dt>
<dd><p>Histogram contructor</p>
</dd>
<dt><a href="#init">init(options, $dl, $histoElmt, $cutOutElmt)</a></dt>
<dd><p>Init ImageProcessingCore</p>
</dd>
<dt><a href="#addPickableLayer">addPickableLayer(layer)</a></dt>
<dd><p>Add pickable layer to the pickableLayers list</p>
</dd>
<dt><a href="#fxyf">fxyf()</a></dt>
<dd><p>Function describing a location on the sphere</p>
</dd>
<dt><a href="#maxPixrad">maxPixrad()</a> ⇒</dt>
<dd><p>Returns the maximum angular distance between a pixel center and its
         corners.</p>
</dd>
<dt><a href="#nside2order">nside2order()</a></dt>
<dd><p>Static function
   Convert nside to order
   (ilog2(nside))</p>
</dd>
<dt><a href="#lonLat2pix">lonLat2pix(order, lon, lat)</a></dt>
<dd><p>Returns pixel index of point on sphere</p>
</dd>
<dt><a href="#getChildren">getChildren()</a></dt>
<dd><p>Create the children of the given pixel</p>
</dd>
<dt><a href="#getPixRes">getPixRes(nside)</a> ⇒</dt>
<dd><p>calculates angular resolution of the pixel map in arc seconds.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#serviceRegistryCallback">serviceRegistryCallback</a> : <code>function</code></dt>
<dd><p>This callback function.</p>
</dd>
<dt><a href="#toggleContextCallback">toggleContextCallback</a> : <code>function</code></dt>
<dd><p>Callback after the context switches.</p>
</dd>
<dt><a href="#serviceRegistryCallback">serviceRegistryCallback</a> : <code>function</code></dt>
<dd><p>This callback function.</p>
</dd>
<dt><a href="#toggleContextCallback">toggleContextCallback</a> : <code>function</code></dt>
<dd><p>Callback after the context switches.</p>
</dd>
<dt><a href="#layerCallback">layerCallback</a> : <code>function</code></dt>
<dd><p>This callback allows to transform FeatureCollection from a GeoJson.</p>
</dd>
<dt><a href="#onreadyCallback">onreadyCallback</a> : <code>function</code></dt>
<dd><p>Callback when the layer is ready.</p>
</dd>
<dt><a href="#navigationCallback">navigationCallback</a> : <code>function</code></dt>
<dd><p>Callback at the end of animation (when stop method is called).</p>
</dd>
</dl>

<a name="module_Animation"></a>

## Animation
Mizar is able to create different types of animation on a globe :
<ul>
    <li>[InertiaAnimation](#module_Animation.InertiaAnimation): Animation simulating inertia for camera navigation</li>
    <li>[InterpolatedAnimation](#module_Animation.InterpolatedAnimation) : Generic animation to interpolate arbitrary values</li>
    <li>[PathAnimation](#module_Animation.PathAnimation) : Animation defined with a path</li>
    <li>[SegmentedAnimation](#module_Animation.SegmentedAnimation) : Animation defined with segments</li>
</ul>

In addition to the classes, a [factory](#module_Animation.AnimationFactory) is available to help for creating
animation. Once the animation is created, the client can handle it by the use of its [interface](#Animation).

**Implements**: [<code>Animation</code>](#Animation)  
**Todo**

- [ ] Describes here and link to the tutos about Animation


* [Animation](#module_Animation)
    * [.AnimationFactory](#module_Animation.AnimationFactory)
        * [.create(type, options)](#module_Animation.AnimationFactory.create) ⇒ [<code>AbstractAnimation</code>](#AbstractAnimation)
    * [.InertiaAnimation](#module_Animation.InertiaAnimation) ⇐ [<code>AbstractAnimation</code>](#AbstractAnimation)
        * [new InertiaAnimation(options)](#new_module_Animation.InertiaAnimation_new)
        * [.getRenderContext()](#AbstractAnimation+getRenderContext)
        * [.getStatus()](#AbstractAnimation+getStatus)
        * [.start()](#AbstractAnimation+start)
        * [.pause()](#AbstractAnimation+pause)
        * [.stop()](#AbstractAnimation+stop)
    * [.InterpolatedAnimation](#module_Animation.InterpolatedAnimation) ⇐ [<code>AbstractAnimation</code>](#AbstractAnimation)
        * [new InterpolatedAnimation(options)](#new_module_Animation.InterpolatedAnimation_new)
        * [.getRenderContext()](#AbstractAnimation+getRenderContext)
        * [.getStatus()](#AbstractAnimation+getStatus)
        * [.start()](#AbstractAnimation+start)
        * [.pause()](#AbstractAnimation+pause)
        * [.stop()](#AbstractAnimation+stop)
    * [.PathAnimation](#module_Animation.PathAnimation) ⇐ [<code>AbstractAnimation</code>](#AbstractAnimation)
        * [new PathAnimation(options)](#new_module_Animation.PathAnimation_new)
        * [.getRenderContext()](#AbstractAnimation+getRenderContext)
        * [.getStatus()](#AbstractAnimation+getStatus)
        * [.start()](#AbstractAnimation+start)
        * [.pause()](#AbstractAnimation+pause)
        * [.stop()](#AbstractAnimation+stop)
    * [.SegmentedAnimation](#module_Animation.SegmentedAnimation) ⇐ [<code>AbstractAnimation</code>](#AbstractAnimation)
        * [new SegmentedAnimation(options)](#new_module_Animation.SegmentedAnimation_new)
        * [.getRenderContext()](#AbstractAnimation+getRenderContext)
        * [.getStatus()](#AbstractAnimation+getStatus)
        * [.start()](#AbstractAnimation+start)
        * [.pause()](#AbstractAnimation+pause)
        * [.stop()](#AbstractAnimation+stop)

<a name="module_Animation.AnimationFactory"></a>

### Animation.AnimationFactory
Factory to create an animation

**Kind**: static class of [<code>Animation</code>](#module_Animation)  
<a name="module_Animation.AnimationFactory.create"></a>

#### AnimationFactory.create(type, options) ⇒ [<code>AbstractAnimation</code>](#AbstractAnimation)
Factory to create an animation.

Creates an animation based on :
<ul>
    <li>the animation type [ANIMATION](#ANIMATION),</li>
    <li>the options for the specific animation</li>
</ul>

Severals animations can be created :
<ul>
    <li>[InertiaAnimation](#module_Animation.InertiaAnimation)</li>
    <li>[InterpolatedAnimation](#module_Animation.InterpolatedAnimation)</li>
    <li>[PathAnimation](#module_Animation.PathAnimation)</li>
    <li>[SegmentedAnimation](#module_Animation.SegmentedAnimation)</li>
</ul>

**Kind**: static method of [<code>AnimationFactory</code>](#module_Animation.AnimationFactory)  
**Returns**: [<code>AbstractAnimation</code>](#AbstractAnimation) - - the interface to handle an animation  
**Throws**:

- <code>RangeError</code> Type not valid - a valid type is included in the list [ANIMATION](#ANIMATION)

**See**

- [InertiaAnimation](#module_Animation.InertiaAnimation) Animation simulating inertia for camera's navigation
- [InterpolatedAnimation](#module_Animation.InterpolatedAnimation) Generic animation to interpolate arbitrary values
- [PathAnimation](#module_Animation.PathAnimation) Defines an animation based on a path
- [SegmentedAnimation](#module_Animation.SegmentedAnimation) Defines an animation based on segments


| Param | Type | Description |
| --- | --- | --- |
| type | [<code>ANIMATION</code>](#ANIMATION) | Type of animation. |
| options | [<code>inertia_configuration</code>](#AbstractAnimation.inertia_configuration) \| [<code>interpolated_configuration</code>](#AbstractAnimation.interpolated_configuration) \| [<code>path_configuration</code>](#AbstractAnimation.path_configuration) \| [<code>segmented_configuration</code>](#AbstractAnimation.segmented_configuration) | See the options for each animation for further information |

<a name="module_Animation.InertiaAnimation"></a>

### Animation.InertiaAnimation ⇐ [<code>AbstractAnimation</code>](#AbstractAnimation)
Animation simulating inertia for camera's navigation.
Inertia is its tendency to retain its velocity: in the absence of external influence, the camera's motion
persists in an uniform rectilinear motion.

**Kind**: static class of [<code>Animation</code>](#module_Animation)  
**Extends**: [<code>AbstractAnimation</code>](#AbstractAnimation)  

* [.InertiaAnimation](#module_Animation.InertiaAnimation) ⇐ [<code>AbstractAnimation</code>](#AbstractAnimation)
    * [new InertiaAnimation(options)](#new_module_Animation.InertiaAnimation_new)
    * [.getRenderContext()](#AbstractAnimation+getRenderContext)
    * [.getStatus()](#AbstractAnimation+getStatus)
    * [.start()](#AbstractAnimation+start)
    * [.pause()](#AbstractAnimation+pause)
    * [.stop()](#AbstractAnimation+stop)

<a name="new_module_Animation.InertiaAnimation_new"></a>

#### new InertiaAnimation(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>inertia_configuration</code>](#AbstractAnimation.inertia_configuration) | Configuration of the Inertia animation |

<a name="AbstractAnimation+getRenderContext"></a>

#### inertiaAnimation.getRenderContext()
**Kind**: instance method of [<code>InertiaAnimation</code>](#module_Animation.InertiaAnimation)  
**Implements**: [<code>getRenderContext</code>](#Animation+getRenderContext)  
<a name="AbstractAnimation+getStatus"></a>

#### inertiaAnimation.getStatus()
**Kind**: instance method of [<code>InertiaAnimation</code>](#module_Animation.InertiaAnimation)  
**Implements**: [<code>getStatus</code>](#Animation+getStatus)  
<a name="AbstractAnimation+start"></a>

#### inertiaAnimation.start()
**Kind**: instance method of [<code>InertiaAnimation</code>](#module_Animation.InertiaAnimation)  
**Implements**: [<code>start</code>](#Animation+start)  
<a name="AbstractAnimation+pause"></a>

#### inertiaAnimation.pause()
**Kind**: instance method of [<code>InertiaAnimation</code>](#module_Animation.InertiaAnimation)  
**Implements**: [<code>pause</code>](#Animation+pause)  
<a name="AbstractAnimation+stop"></a>

#### inertiaAnimation.stop()
**Kind**: instance method of [<code>InertiaAnimation</code>](#module_Animation.InertiaAnimation)  
**Implements**: [<code>stop</code>](#Animation+stop)  
<a name="module_Animation.InterpolatedAnimation"></a>

### Animation.InterpolatedAnimation ⇐ [<code>AbstractAnimation</code>](#AbstractAnimation)
Generic animation to interpolate arbitrary values
The animation will interpolate between startValue and endValue, using the
interpolateFunction(t, startValue, endValue) (t [0,1])
The interpolated value is then given to the setFunction(value)

**Kind**: static class of [<code>Animation</code>](#module_Animation)  
**Extends**: [<code>AbstractAnimation</code>](#AbstractAnimation)  
**Todo**

- [ ] Create a tutorial with a simple InterpolatedAnimation on Mars


* [.InterpolatedAnimation](#module_Animation.InterpolatedAnimation) ⇐ [<code>AbstractAnimation</code>](#AbstractAnimation)
    * [new InterpolatedAnimation(options)](#new_module_Animation.InterpolatedAnimation_new)
    * [.getRenderContext()](#AbstractAnimation+getRenderContext)
    * [.getStatus()](#AbstractAnimation+getStatus)
    * [.start()](#AbstractAnimation+start)
    * [.pause()](#AbstractAnimation+pause)
    * [.stop()](#AbstractAnimation+stop)

<a name="new_module_Animation.InterpolatedAnimation_new"></a>

#### new InterpolatedAnimation(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>interpolated_configuration</code>](#AbstractAnimation.interpolated_configuration) | Configuration of the InterpolatedAnimation |

<a name="AbstractAnimation+getRenderContext"></a>

#### interpolatedAnimation.getRenderContext()
**Kind**: instance method of [<code>InterpolatedAnimation</code>](#module_Animation.InterpolatedAnimation)  
**Implements**: [<code>getRenderContext</code>](#Animation+getRenderContext)  
<a name="AbstractAnimation+getStatus"></a>

#### interpolatedAnimation.getStatus()
**Kind**: instance method of [<code>InterpolatedAnimation</code>](#module_Animation.InterpolatedAnimation)  
**Implements**: [<code>getStatus</code>](#Animation+getStatus)  
<a name="AbstractAnimation+start"></a>

#### interpolatedAnimation.start()
**Kind**: instance method of [<code>InterpolatedAnimation</code>](#module_Animation.InterpolatedAnimation)  
**Implements**: [<code>start</code>](#Animation+start)  
<a name="AbstractAnimation+pause"></a>

#### interpolatedAnimation.pause()
**Kind**: instance method of [<code>InterpolatedAnimation</code>](#module_Animation.InterpolatedAnimation)  
**Implements**: [<code>pause</code>](#Animation+pause)  
<a name="AbstractAnimation+stop"></a>

#### interpolatedAnimation.stop()
**Kind**: instance method of [<code>InterpolatedAnimation</code>](#module_Animation.InterpolatedAnimation)  
**Implements**: [<code>stop</code>](#Animation+stop)  
<a name="module_Animation.PathAnimation"></a>

### Animation.PathAnimation ⇐ [<code>AbstractAnimation</code>](#AbstractAnimation)
PathAnimation is an animation defined with a path.

**Kind**: static class of [<code>Animation</code>](#module_Animation)  
**Extends**: [<code>AbstractAnimation</code>](#AbstractAnimation)  
**Todo**

- [ ] Create a tutorial with a simple PathAnimation on Mars


* [.PathAnimation](#module_Animation.PathAnimation) ⇐ [<code>AbstractAnimation</code>](#AbstractAnimation)
    * [new PathAnimation(options)](#new_module_Animation.PathAnimation_new)
    * [.getRenderContext()](#AbstractAnimation+getRenderContext)
    * [.getStatus()](#AbstractAnimation+getStatus)
    * [.start()](#AbstractAnimation+start)
    * [.pause()](#AbstractAnimation+pause)
    * [.stop()](#AbstractAnimation+stop)

<a name="new_module_Animation.PathAnimation_new"></a>

#### new PathAnimation(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>path_configuration</code>](#AbstractAnimation.path_configuration) | Configuration of the animation |

<a name="AbstractAnimation+getRenderContext"></a>

#### pathAnimation.getRenderContext()
**Kind**: instance method of [<code>PathAnimation</code>](#module_Animation.PathAnimation)  
**Implements**: [<code>getRenderContext</code>](#Animation+getRenderContext)  
<a name="AbstractAnimation+getStatus"></a>

#### pathAnimation.getStatus()
**Kind**: instance method of [<code>PathAnimation</code>](#module_Animation.PathAnimation)  
**Implements**: [<code>getStatus</code>](#Animation+getStatus)  
<a name="AbstractAnimation+start"></a>

#### pathAnimation.start()
**Kind**: instance method of [<code>PathAnimation</code>](#module_Animation.PathAnimation)  
**Implements**: [<code>start</code>](#Animation+start)  
<a name="AbstractAnimation+pause"></a>

#### pathAnimation.pause()
**Kind**: instance method of [<code>PathAnimation</code>](#module_Animation.PathAnimation)  
**Implements**: [<code>pause</code>](#Animation+pause)  
<a name="AbstractAnimation+stop"></a>

#### pathAnimation.stop()
**Kind**: instance method of [<code>PathAnimation</code>](#module_Animation.PathAnimation)  
**Implements**: [<code>stop</code>](#Animation+stop)  
<a name="module_Animation.SegmentedAnimation"></a>

### Animation.SegmentedAnimation ⇐ [<code>AbstractAnimation</code>](#AbstractAnimation)
SegmentedAnimation is an animation defined with segments.
Each segment has a [start,end] pair of 't' value and a [start,end] pair of
values that will be interpolated with the interpolator set on the segment.
When the animation runs, a t parameter is mapped to [0,1] according to
current time and animation duration.
The current segment is then looked up with that 't' value and used to interpolate
the animation's current value.

**Kind**: static class of [<code>Animation</code>](#module_Animation)  
**Extends**: [<code>AbstractAnimation</code>](#AbstractAnimation)  

* [.SegmentedAnimation](#module_Animation.SegmentedAnimation) ⇐ [<code>AbstractAnimation</code>](#AbstractAnimation)
    * [new SegmentedAnimation(options)](#new_module_Animation.SegmentedAnimation_new)
    * [.getRenderContext()](#AbstractAnimation+getRenderContext)
    * [.getStatus()](#AbstractAnimation+getStatus)
    * [.start()](#AbstractAnimation+start)
    * [.pause()](#AbstractAnimation+pause)
    * [.stop()](#AbstractAnimation+stop)

<a name="new_module_Animation.SegmentedAnimation_new"></a>

#### new SegmentedAnimation(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>segmented_configuration</code>](#AbstractAnimation.segmented_configuration) | Configuration of the animation |

<a name="AbstractAnimation+getRenderContext"></a>

#### segmentedAnimation.getRenderContext()
**Kind**: instance method of [<code>SegmentedAnimation</code>](#module_Animation.SegmentedAnimation)  
**Implements**: [<code>getRenderContext</code>](#Animation+getRenderContext)  
<a name="AbstractAnimation+getStatus"></a>

#### segmentedAnimation.getStatus()
**Kind**: instance method of [<code>SegmentedAnimation</code>](#module_Animation.SegmentedAnimation)  
**Implements**: [<code>getStatus</code>](#Animation+getStatus)  
<a name="AbstractAnimation+start"></a>

#### segmentedAnimation.start()
**Kind**: instance method of [<code>SegmentedAnimation</code>](#module_Animation.SegmentedAnimation)  
**Implements**: [<code>start</code>](#Animation+start)  
<a name="AbstractAnimation+pause"></a>

#### segmentedAnimation.pause()
**Kind**: instance method of [<code>SegmentedAnimation</code>](#module_Animation.SegmentedAnimation)  
**Implements**: [<code>pause</code>](#Animation+pause)  
<a name="AbstractAnimation+stop"></a>

#### segmentedAnimation.stop()
**Kind**: instance method of [<code>SegmentedAnimation</code>](#module_Animation.SegmentedAnimation)  
**Implements**: [<code>stop</code>](#Animation+stop)  
<a name="module_Context"></a>

## Context
Mizar is able to handle different types of context.
<p>
A context is a concept that brings together :
<ul>
    <li>a webGL [globe](#AbstractGlobe)</li>
    <li>a [coordinate reference system](#AbstractCrs)</li>
    <li>a [navigation](#AbstractNavigation)</li>
</ul>
<table border="1">
    <tr>
        <td><img src="../doc/images/nav_astro.png" width="200px"/></td>
        <td>[SkyContext](#module_Context.SkyContext)</td>
        <td>A context representing a sky</td>
    </tr>
    <tr>
        <td><img src="../doc/images/nav_planet.png" width="200px"/></td>
        <td>[PlanetContext](#module_Context.PlanetContext)</td>
        <td>A context representing a planet</td>
    </tr>
</table>

The context is automatically instantiated by the method createContext from [Mizar](#Mizar).
<br/>
In addition to the classes, a [factory](#module_Context.ContextFactory) and a [context manager](ContextManager)
are availables to help for creating context. Once the context is created, the client can handle it by the use of its
[interface](#Context).

**Implements**: [<code>Context</code>](#Context)  

* [Context](#module_Context)
    * [.ContextFactory](#module_Context.ContextFactory)
        * [.create(type, configuration, options)](#module_Context.ContextFactory.create) ⇒ [<code>Context</code>](#Context)
    * [.PlanetContext](#module_Context.PlanetContext) ⇐ [<code>AbstractContext</code>](#AbstractContext)
        * [new PlanetContext(mizarConfiguration, options)](#new_module_Context.PlanetContext_new)
        * [._fillDataProvider(layer, mizarDescription)](#AbstractContext+_fillDataProvider)
        * [.getTileManager()](#AbstractContext+getTileManager)
        * [.registerNoStandardDataProvider(type, loadFunc)](#AbstractContext+registerNoStandardDataProvider)
        * [.getContextConfiguration()](#AbstractContext+getContextConfiguration)
        * [.getMizarConfiguration()](#AbstractContext+getMizarConfiguration)
        * [.getLonLatFromPixel()](#AbstractContext+getLonLatFromPixel)
        * [.getPixelFromLonLat()](#AbstractContext+getPixelFromLonLat)
        * [.getElevation()](#AbstractContext+getElevation)
        * [.getPositionTracker()](#AbstractContext+getPositionTracker)
        * [.getElevationTracker()](#AbstractContext+getElevationTracker)
        * [.getLayers()](#AbstractContext+getLayers)
        * [.getLayerByID()](#AbstractContext+getLayerByID)
        * [.getLayerByName()](#AbstractContext+getLayerByName)
        * [.addLayer()](#AbstractContext+addLayer)
        * [.removeLayer()](#AbstractContext+removeLayer)
        * [.removeAllLayers()](#AbstractContext+removeAllLayers)
        * [.addDraw()](#AbstractContext+addDraw)
        * [.removeDraw()](#AbstractContext+removeDraw)
        * [.initTouchNavigation(options)](#AbstractContext+initTouchNavigation)
        * [.refresh()](#AbstractContext+refresh)
        * [.initCanvas(canvas)](#AbstractContext+initCanvas)
        * [.iniGlobeEvents(globe)](#AbstractContext+iniGlobeEvents)
        * [.show()](#AbstractContext+show)
        * [.showComponents()](#AbstractContext+showComponents)
        * [.hideComponents()](#AbstractContext+hideComponents)
        * [.hide()](#AbstractContext+hide)
        * [.setComponentVisibility()](#AbstractContext+setComponentVisibility)
        * [.showAdditionalLayers()](#AbstractContext+showAdditionalLayers)
        * [.hideAdditionalLayers()](#AbstractContext+hideAdditionalLayers)
        * [.setBackgroundLayer()](#AbstractContext+setBackgroundLayer)
        * [.setBackgroundLayerByID()](#AbstractContext+setBackgroundLayerByID)
        * [.getAdditionalLayers()](#AbstractContext+getAdditionalLayers)
        * [.getRenderContext()](#AbstractContext+getRenderContext)
        * *[.disbable()](#AbstractContext+disbable)*
        * *[.enable()](#AbstractContext+enable)*
        * *[.setCompassVisible()](#AbstractContext+setCompassVisible)*
        * [.getMode()](#AbstractContext+getMode)
        * *[.setCoordinateSystem()](#AbstractContext+setCoordinateSystem)*
        * [.getNavigation()](#AbstractContext+getNavigation)
        * [.getCoordinateSystem()](#AbstractContext+getCoordinateSystem)
        * [.addAnimation()](#AbstractContext+addAnimation)
        * [.removeAnimation()](#AbstractContext+removeAnimation)
        * [.render()](#AbstractContext+render)
        * [.dispose()](#AbstractContext+dispose)
        * *[.destroy()](#AbstractContext+destroy)*
    * [.SkyContext](#module_Context.SkyContext) ⇐ [<code>AbstractContext</code>](#AbstractContext)
        * [new SkyContext(mizarConfiguration, options)](#new_module_Context.SkyContext_new)
        * [._fillDataProvider(layer, mizarDescription)](#AbstractContext+_fillDataProvider)
        * [.getTileManager()](#AbstractContext+getTileManager)
        * [.registerNoStandardDataProvider(type, loadFunc)](#AbstractContext+registerNoStandardDataProvider)
        * [.getContextConfiguration()](#AbstractContext+getContextConfiguration)
        * [.getMizarConfiguration()](#AbstractContext+getMizarConfiguration)
        * [.getLonLatFromPixel()](#AbstractContext+getLonLatFromPixel)
        * [.getPixelFromLonLat()](#AbstractContext+getPixelFromLonLat)
        * [.getElevation()](#AbstractContext+getElevation)
        * [.getPositionTracker()](#AbstractContext+getPositionTracker)
        * [.getElevationTracker()](#AbstractContext+getElevationTracker)
        * [.getLayers()](#AbstractContext+getLayers)
        * [.getLayerByID()](#AbstractContext+getLayerByID)
        * [.getLayerByName()](#AbstractContext+getLayerByName)
        * [.addLayer()](#AbstractContext+addLayer)
        * [.removeLayer()](#AbstractContext+removeLayer)
        * [.removeAllLayers()](#AbstractContext+removeAllLayers)
        * [.addDraw()](#AbstractContext+addDraw)
        * [.removeDraw()](#AbstractContext+removeDraw)
        * [.initTouchNavigation(options)](#AbstractContext+initTouchNavigation)
        * [.refresh()](#AbstractContext+refresh)
        * [.initCanvas(canvas)](#AbstractContext+initCanvas)
        * [.iniGlobeEvents(globe)](#AbstractContext+iniGlobeEvents)
        * [.show()](#AbstractContext+show)
        * [.showComponents()](#AbstractContext+showComponents)
        * [.hideComponents()](#AbstractContext+hideComponents)
        * [.hide()](#AbstractContext+hide)
        * [.setComponentVisibility()](#AbstractContext+setComponentVisibility)
        * [.showAdditionalLayers()](#AbstractContext+showAdditionalLayers)
        * [.hideAdditionalLayers()](#AbstractContext+hideAdditionalLayers)
        * [.setBackgroundLayer()](#AbstractContext+setBackgroundLayer)
        * [.setBackgroundLayerByID()](#AbstractContext+setBackgroundLayerByID)
        * [.getAdditionalLayers()](#AbstractContext+getAdditionalLayers)
        * [.getRenderContext()](#AbstractContext+getRenderContext)
        * *[.disbable()](#AbstractContext+disbable)*
        * *[.enable()](#AbstractContext+enable)*
        * *[.setCompassVisible()](#AbstractContext+setCompassVisible)*
        * [.getMode()](#AbstractContext+getMode)
        * *[.setCoordinateSystem()](#AbstractContext+setCoordinateSystem)*
        * [.getNavigation()](#AbstractContext+getNavigation)
        * [.getCoordinateSystem()](#AbstractContext+getCoordinateSystem)
        * [.addAnimation()](#AbstractContext+addAnimation)
        * [.removeAnimation()](#AbstractContext+removeAnimation)
        * [.render()](#AbstractContext+render)
        * [.dispose()](#AbstractContext+dispose)
        * *[.destroy()](#AbstractContext+destroy)*

<a name="module_Context.ContextFactory"></a>

### Context.ContextFactory
Factory to create a context

**Kind**: static class of [<code>Context</code>](#module_Context)  
<a name="module_Context.ContextFactory.create"></a>

#### ContextFactory.create(type, configuration, options) ⇒ [<code>Context</code>](#Context)
Factory to create a context.

Creates a context based on :
<ul>
    <li>the context type [CONTEXT](#CONTEXT),</li>
    <li>the global Mizar's configuration,</li>
    <li>the options for the specific context</li>
</ul>

**Kind**: static method of [<code>ContextFactory</code>](#module_Context.ContextFactory)  
**Returns**: [<code>Context</code>](#Context) - - the object to handle an animation  
**Throws**:

- <code>RangeError</code> Type not valid - a valid type is included in the list [CONTEXT](#CONTEXT)


| Param | Type | Description |
| --- | --- | --- |
| type | [<code>CONTEXT</code>](#CONTEXT) | Type of animation. |
| configuration | <code>Object</code> | see options.configuration for [Mizar](#Mizar) |
| options | <code>Object</code> | See options.planetContext or options.skyContext configuration for [Mizar](#Mizar) |

<a name="module_Context.PlanetContext"></a>

### Context.PlanetContext ⇐ [<code>AbstractContext</code>](#AbstractContext)
Virtual globe where the camera is outside the globe.
When an error happens at the initialisation, a message is displayed

**Kind**: static class of [<code>Context</code>](#module_Context)  
**Extends**: [<code>AbstractContext</code>](#AbstractContext)  

* [.PlanetContext](#module_Context.PlanetContext) ⇐ [<code>AbstractContext</code>](#AbstractContext)
    * [new PlanetContext(mizarConfiguration, options)](#new_module_Context.PlanetContext_new)
    * [._fillDataProvider(layer, mizarDescription)](#AbstractContext+_fillDataProvider)
    * [.getTileManager()](#AbstractContext+getTileManager)
    * [.registerNoStandardDataProvider(type, loadFunc)](#AbstractContext+registerNoStandardDataProvider)
    * [.getContextConfiguration()](#AbstractContext+getContextConfiguration)
    * [.getMizarConfiguration()](#AbstractContext+getMizarConfiguration)
    * [.getLonLatFromPixel()](#AbstractContext+getLonLatFromPixel)
    * [.getPixelFromLonLat()](#AbstractContext+getPixelFromLonLat)
    * [.getElevation()](#AbstractContext+getElevation)
    * [.getPositionTracker()](#AbstractContext+getPositionTracker)
    * [.getElevationTracker()](#AbstractContext+getElevationTracker)
    * [.getLayers()](#AbstractContext+getLayers)
    * [.getLayerByID()](#AbstractContext+getLayerByID)
    * [.getLayerByName()](#AbstractContext+getLayerByName)
    * [.addLayer()](#AbstractContext+addLayer)
    * [.removeLayer()](#AbstractContext+removeLayer)
    * [.removeAllLayers()](#AbstractContext+removeAllLayers)
    * [.addDraw()](#AbstractContext+addDraw)
    * [.removeDraw()](#AbstractContext+removeDraw)
    * [.initTouchNavigation(options)](#AbstractContext+initTouchNavigation)
    * [.refresh()](#AbstractContext+refresh)
    * [.initCanvas(canvas)](#AbstractContext+initCanvas)
    * [.iniGlobeEvents(globe)](#AbstractContext+iniGlobeEvents)
    * [.show()](#AbstractContext+show)
    * [.showComponents()](#AbstractContext+showComponents)
    * [.hideComponents()](#AbstractContext+hideComponents)
    * [.hide()](#AbstractContext+hide)
    * [.setComponentVisibility()](#AbstractContext+setComponentVisibility)
    * [.showAdditionalLayers()](#AbstractContext+showAdditionalLayers)
    * [.hideAdditionalLayers()](#AbstractContext+hideAdditionalLayers)
    * [.setBackgroundLayer()](#AbstractContext+setBackgroundLayer)
    * [.setBackgroundLayerByID()](#AbstractContext+setBackgroundLayerByID)
    * [.getAdditionalLayers()](#AbstractContext+getAdditionalLayers)
    * [.getRenderContext()](#AbstractContext+getRenderContext)
    * *[.disbable()](#AbstractContext+disbable)*
    * *[.enable()](#AbstractContext+enable)*
    * *[.setCompassVisible()](#AbstractContext+setCompassVisible)*
    * [.getMode()](#AbstractContext+getMode)
    * *[.setCoordinateSystem()](#AbstractContext+setCoordinateSystem)*
    * [.getNavigation()](#AbstractContext+getNavigation)
    * [.getCoordinateSystem()](#AbstractContext+getCoordinateSystem)
    * [.addAnimation()](#AbstractContext+addAnimation)
    * [.removeAnimation()](#AbstractContext+removeAnimation)
    * [.render()](#AbstractContext+render)
    * [.dispose()](#AbstractContext+dispose)
    * *[.destroy()](#AbstractContext+destroy)*

<a name="new_module_Context.PlanetContext_new"></a>

#### new PlanetContext(mizarConfiguration, options)

| Param | Type | Description |
| --- | --- | --- |
| mizarConfiguration | [<code>configuration</code>](#Mizar.configuration) | mizar configuration |
| options | [<code>planetContext</code>](#AbstractContext.planetContext) | planet context configuration |

<a name="AbstractContext+_fillDataProvider"></a>

#### planetContext._fillDataProvider(layer, mizarDescription)
Fill data-provider-type layer by features coming from data object

**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Access**: protected  

| Param | Type | Description |
| --- | --- | --- |
| layer | [<code>Layer</code>](#Layer) | layer in which data should be added. |
| mizarDescription | <code>Object</code> | See the base properties [configuration](#AbstractLayer.configuration) and a specific layer for specific properties |

<a name="AbstractContext+getTileManager"></a>

#### planetContext.getTileManager()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getTileManager</code>](#Context+getTileManager)  
<a name="AbstractContext+registerNoStandardDataProvider"></a>

#### planetContext.registerNoStandardDataProvider(type, loadFunc)
Registers no standard data provider and call them in the addLayer method.

**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | data provider key |
| loadFunc | <code>function</code> | Function |

**Example** *(Registers planets on the sky)*  
```js
  var planetProvider = ProviderFactory.create(Constants.PROVIDER.Planet);
  this.registerNoStandardDataProvider("planets", planetProvider.loadFiles);
```
<a name="AbstractContext+getContextConfiguration"></a>

#### planetContext.getContextConfiguration()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getContextConfiguration</code>](#Context+getContextConfiguration)  
<a name="AbstractContext+getMizarConfiguration"></a>

#### planetContext.getMizarConfiguration()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getMizarConfiguration</code>](#Context+getMizarConfiguration)  
<a name="AbstractContext+getLonLatFromPixel"></a>

#### planetContext.getLonLatFromPixel()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getLonLatFromPixel</code>](#Context+getLonLatFromPixel)  
<a name="AbstractContext+getPixelFromLonLat"></a>

#### planetContext.getPixelFromLonLat()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getPixelFromLonLat</code>](#Context+getPixelFromLonLat)  
<a name="AbstractContext+getElevation"></a>

#### planetContext.getElevation()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getElevation</code>](#Context+getElevation)  
<a name="AbstractContext+getPositionTracker"></a>

#### planetContext.getPositionTracker()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getPositionTracker</code>](#Context+getPositionTracker)  
<a name="AbstractContext+getElevationTracker"></a>

#### planetContext.getElevationTracker()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getElevationTracker</code>](#Context+getElevationTracker)  
<a name="AbstractContext+getLayers"></a>

#### planetContext.getLayers()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getLayers</code>](#Context+getLayers)  
<a name="AbstractContext+getLayerByID"></a>

#### planetContext.getLayerByID()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getLayerByID</code>](#Context+getLayerByID)  
<a name="AbstractContext+getLayerByName"></a>

#### planetContext.getLayerByName()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getLayerByName</code>](#Context+getLayerByName)  
<a name="AbstractContext+addLayer"></a>

#### planetContext.addLayer()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>addLayer</code>](#Context+addLayer)  
<a name="AbstractContext+removeLayer"></a>

#### planetContext.removeLayer()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>removeLayer</code>](#Context+removeLayer)  
<a name="AbstractContext+removeAllLayers"></a>

#### planetContext.removeAllLayers()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>removeAllLayers</code>](#Context+removeAllLayers)  
<a name="AbstractContext+addDraw"></a>

#### planetContext.addDraw()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>addDraw</code>](#Context+addDraw)  
<a name="AbstractContext+removeDraw"></a>

#### planetContext.removeDraw()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>removeDraw</code>](#Context+removeDraw)  
<a name="AbstractContext+initTouchNavigation"></a>

#### planetContext.initTouchNavigation(options)
Initializes the touch navigation handler.

**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | to add touch navigation |
| options.navigation | [<code>Navigation</code>](#Navigation) | Navigation object |

<a name="AbstractContext+refresh"></a>

#### planetContext.refresh()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>refresh</code>](#Context+refresh)  
<a name="AbstractContext+initCanvas"></a>

#### planetContext.initCanvas(canvas)
Initialization of the canvas element.
When no canvas element is provided, sets to full screen.

**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  

| Param | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> | Canvas object |
| canvas.parentElement | <code>Object</code> | HTML object |

<a name="AbstractContext+iniGlobeEvents"></a>

#### planetContext.iniGlobeEvents(globe)
Initializes the planet or sky events.

**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | Planet or Sky object |

<a name="AbstractContext+show"></a>

#### planetContext.show()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>show</code>](#Context+show)  
<a name="AbstractContext+showComponents"></a>

#### planetContext.showComponents()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>showComponents</code>](#Context+showComponents)  
<a name="AbstractContext+hideComponents"></a>

#### planetContext.hideComponents()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>hideComponents</code>](#Context+hideComponents)  
<a name="AbstractContext+hide"></a>

#### planetContext.hide()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>hide</code>](#Context+hide)  
<a name="AbstractContext+setComponentVisibility"></a>

#### planetContext.setComponentVisibility()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>setComponentVisibility</code>](#Context+setComponentVisibility)  
<a name="AbstractContext+showAdditionalLayers"></a>

#### planetContext.showAdditionalLayers()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>showAdditionalLayers</code>](#Context+showAdditionalLayers)  
<a name="AbstractContext+hideAdditionalLayers"></a>

#### planetContext.hideAdditionalLayers()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>hideAdditionalLayers</code>](#Context+hideAdditionalLayers)  
<a name="AbstractContext+setBackgroundLayer"></a>

#### planetContext.setBackgroundLayer()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>setBackgroundLayer</code>](#Context+setBackgroundLayer)  
<a name="AbstractContext+setBackgroundLayerByID"></a>

#### planetContext.setBackgroundLayerByID()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>setBackgroundLayerByID</code>](#Context+setBackgroundLayerByID)  
<a name="AbstractContext+getAdditionalLayers"></a>

#### planetContext.getAdditionalLayers()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getAdditionalLayers</code>](#Context+getAdditionalLayers)  
<a name="AbstractContext+getRenderContext"></a>

#### planetContext.getRenderContext()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getRenderContext</code>](#Context+getRenderContext)  
<a name="AbstractContext+disbable"></a>

#### *planetContext.disbable()*
**Kind**: instance abstract method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
<a name="AbstractContext+enable"></a>

#### *planetContext.enable()*
**Kind**: instance abstract method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>enable</code>](#Context+enable)  
<a name="AbstractContext+setCompassVisible"></a>

#### *planetContext.setCompassVisible()*
**Kind**: instance abstract method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>setCompassVisible</code>](#Context+setCompassVisible)  
<a name="AbstractContext+getMode"></a>

#### planetContext.getMode()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getMode</code>](#Context+getMode)  
<a name="AbstractContext+setCoordinateSystem"></a>

#### *planetContext.setCoordinateSystem()*
**Kind**: instance abstract method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>setCoordinateSystem</code>](#Context+setCoordinateSystem)  
<a name="AbstractContext+getNavigation"></a>

#### planetContext.getNavigation()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getNavigation</code>](#Context+getNavigation)  
<a name="AbstractContext+getCoordinateSystem"></a>

#### planetContext.getCoordinateSystem()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>getCoordinateSystem</code>](#Context+getCoordinateSystem)  
<a name="AbstractContext+addAnimation"></a>

#### planetContext.addAnimation()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>addAnimation</code>](#Context+addAnimation)  
<a name="AbstractContext+removeAnimation"></a>

#### planetContext.removeAnimation()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>removeAnimation</code>](#Context+removeAnimation)  
<a name="AbstractContext+render"></a>

#### planetContext.render()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: <code>Context#render</code>  
<a name="AbstractContext+dispose"></a>

#### planetContext.dispose()
**Kind**: instance method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>dispose</code>](#Context+dispose)  
<a name="AbstractContext+destroy"></a>

#### *planetContext.destroy()*
**Kind**: instance abstract method of [<code>PlanetContext</code>](#module_Context.PlanetContext)  
**Implements**: [<code>destroy</code>](#Context+destroy)  
<a name="module_Context.SkyContext"></a>

### Context.SkyContext ⇐ [<code>AbstractContext</code>](#AbstractContext)
Virtual globe where the camera is inside the globe.<br/>
When an error happens at the initialisation, a message is displayed

**Kind**: static class of [<code>Context</code>](#module_Context)  
**Extends**: [<code>AbstractContext</code>](#AbstractContext)  

* [.SkyContext](#module_Context.SkyContext) ⇐ [<code>AbstractContext</code>](#AbstractContext)
    * [new SkyContext(mizarConfiguration, options)](#new_module_Context.SkyContext_new)
    * [._fillDataProvider(layer, mizarDescription)](#AbstractContext+_fillDataProvider)
    * [.getTileManager()](#AbstractContext+getTileManager)
    * [.registerNoStandardDataProvider(type, loadFunc)](#AbstractContext+registerNoStandardDataProvider)
    * [.getContextConfiguration()](#AbstractContext+getContextConfiguration)
    * [.getMizarConfiguration()](#AbstractContext+getMizarConfiguration)
    * [.getLonLatFromPixel()](#AbstractContext+getLonLatFromPixel)
    * [.getPixelFromLonLat()](#AbstractContext+getPixelFromLonLat)
    * [.getElevation()](#AbstractContext+getElevation)
    * [.getPositionTracker()](#AbstractContext+getPositionTracker)
    * [.getElevationTracker()](#AbstractContext+getElevationTracker)
    * [.getLayers()](#AbstractContext+getLayers)
    * [.getLayerByID()](#AbstractContext+getLayerByID)
    * [.getLayerByName()](#AbstractContext+getLayerByName)
    * [.addLayer()](#AbstractContext+addLayer)
    * [.removeLayer()](#AbstractContext+removeLayer)
    * [.removeAllLayers()](#AbstractContext+removeAllLayers)
    * [.addDraw()](#AbstractContext+addDraw)
    * [.removeDraw()](#AbstractContext+removeDraw)
    * [.initTouchNavigation(options)](#AbstractContext+initTouchNavigation)
    * [.refresh()](#AbstractContext+refresh)
    * [.initCanvas(canvas)](#AbstractContext+initCanvas)
    * [.iniGlobeEvents(globe)](#AbstractContext+iniGlobeEvents)
    * [.show()](#AbstractContext+show)
    * [.showComponents()](#AbstractContext+showComponents)
    * [.hideComponents()](#AbstractContext+hideComponents)
    * [.hide()](#AbstractContext+hide)
    * [.setComponentVisibility()](#AbstractContext+setComponentVisibility)
    * [.showAdditionalLayers()](#AbstractContext+showAdditionalLayers)
    * [.hideAdditionalLayers()](#AbstractContext+hideAdditionalLayers)
    * [.setBackgroundLayer()](#AbstractContext+setBackgroundLayer)
    * [.setBackgroundLayerByID()](#AbstractContext+setBackgroundLayerByID)
    * [.getAdditionalLayers()](#AbstractContext+getAdditionalLayers)
    * [.getRenderContext()](#AbstractContext+getRenderContext)
    * *[.disbable()](#AbstractContext+disbable)*
    * *[.enable()](#AbstractContext+enable)*
    * *[.setCompassVisible()](#AbstractContext+setCompassVisible)*
    * [.getMode()](#AbstractContext+getMode)
    * *[.setCoordinateSystem()](#AbstractContext+setCoordinateSystem)*
    * [.getNavigation()](#AbstractContext+getNavigation)
    * [.getCoordinateSystem()](#AbstractContext+getCoordinateSystem)
    * [.addAnimation()](#AbstractContext+addAnimation)
    * [.removeAnimation()](#AbstractContext+removeAnimation)
    * [.render()](#AbstractContext+render)
    * [.dispose()](#AbstractContext+dispose)
    * *[.destroy()](#AbstractContext+destroy)*

<a name="new_module_Context.SkyContext_new"></a>

#### new SkyContext(mizarConfiguration, options)

| Param | Type | Description |
| --- | --- | --- |
| mizarConfiguration | [<code>configuration</code>](#Mizar.configuration) | mizar configuration |
| options | [<code>skyContext</code>](#AbstractContext.skyContext) | skyContext configuration |

<a name="AbstractContext+_fillDataProvider"></a>

#### skyContext._fillDataProvider(layer, mizarDescription)
Fill data-provider-type layer by features coming from data object

**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Access**: protected  

| Param | Type | Description |
| --- | --- | --- |
| layer | [<code>Layer</code>](#Layer) | layer in which data should be added. |
| mizarDescription | <code>Object</code> | See the base properties [configuration](#AbstractLayer.configuration) and a specific layer for specific properties |

<a name="AbstractContext+getTileManager"></a>

#### skyContext.getTileManager()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getTileManager</code>](#Context+getTileManager)  
<a name="AbstractContext+registerNoStandardDataProvider"></a>

#### skyContext.registerNoStandardDataProvider(type, loadFunc)
Registers no standard data provider and call them in the addLayer method.

**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | data provider key |
| loadFunc | <code>function</code> | Function |

**Example** *(Registers planets on the sky)*  
```js
  var planetProvider = ProviderFactory.create(Constants.PROVIDER.Planet);
  this.registerNoStandardDataProvider("planets", planetProvider.loadFiles);
```
<a name="AbstractContext+getContextConfiguration"></a>

#### skyContext.getContextConfiguration()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getContextConfiguration</code>](#Context+getContextConfiguration)  
<a name="AbstractContext+getMizarConfiguration"></a>

#### skyContext.getMizarConfiguration()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getMizarConfiguration</code>](#Context+getMizarConfiguration)  
<a name="AbstractContext+getLonLatFromPixel"></a>

#### skyContext.getLonLatFromPixel()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getLonLatFromPixel</code>](#Context+getLonLatFromPixel)  
<a name="AbstractContext+getPixelFromLonLat"></a>

#### skyContext.getPixelFromLonLat()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getPixelFromLonLat</code>](#Context+getPixelFromLonLat)  
<a name="AbstractContext+getElevation"></a>

#### skyContext.getElevation()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getElevation</code>](#Context+getElevation)  
<a name="AbstractContext+getPositionTracker"></a>

#### skyContext.getPositionTracker()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getPositionTracker</code>](#Context+getPositionTracker)  
<a name="AbstractContext+getElevationTracker"></a>

#### skyContext.getElevationTracker()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getElevationTracker</code>](#Context+getElevationTracker)  
<a name="AbstractContext+getLayers"></a>

#### skyContext.getLayers()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getLayers</code>](#Context+getLayers)  
<a name="AbstractContext+getLayerByID"></a>

#### skyContext.getLayerByID()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getLayerByID</code>](#Context+getLayerByID)  
<a name="AbstractContext+getLayerByName"></a>

#### skyContext.getLayerByName()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getLayerByName</code>](#Context+getLayerByName)  
<a name="AbstractContext+addLayer"></a>

#### skyContext.addLayer()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>addLayer</code>](#Context+addLayer)  
<a name="AbstractContext+removeLayer"></a>

#### skyContext.removeLayer()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>removeLayer</code>](#Context+removeLayer)  
<a name="AbstractContext+removeAllLayers"></a>

#### skyContext.removeAllLayers()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>removeAllLayers</code>](#Context+removeAllLayers)  
<a name="AbstractContext+addDraw"></a>

#### skyContext.addDraw()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>addDraw</code>](#Context+addDraw)  
<a name="AbstractContext+removeDraw"></a>

#### skyContext.removeDraw()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>removeDraw</code>](#Context+removeDraw)  
<a name="AbstractContext+initTouchNavigation"></a>

#### skyContext.initTouchNavigation(options)
Initializes the touch navigation handler.

**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | to add touch navigation |
| options.navigation | [<code>Navigation</code>](#Navigation) | Navigation object |

<a name="AbstractContext+refresh"></a>

#### skyContext.refresh()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>refresh</code>](#Context+refresh)  
<a name="AbstractContext+initCanvas"></a>

#### skyContext.initCanvas(canvas)
Initialization of the canvas element.
When no canvas element is provided, sets to full screen.

**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  

| Param | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> | Canvas object |
| canvas.parentElement | <code>Object</code> | HTML object |

<a name="AbstractContext+iniGlobeEvents"></a>

#### skyContext.iniGlobeEvents(globe)
Initializes the planet or sky events.

**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | Planet or Sky object |

<a name="AbstractContext+show"></a>

#### skyContext.show()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>show</code>](#Context+show)  
<a name="AbstractContext+showComponents"></a>

#### skyContext.showComponents()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>showComponents</code>](#Context+showComponents)  
<a name="AbstractContext+hideComponents"></a>

#### skyContext.hideComponents()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>hideComponents</code>](#Context+hideComponents)  
<a name="AbstractContext+hide"></a>

#### skyContext.hide()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>hide</code>](#Context+hide)  
<a name="AbstractContext+setComponentVisibility"></a>

#### skyContext.setComponentVisibility()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>setComponentVisibility</code>](#Context+setComponentVisibility)  
<a name="AbstractContext+showAdditionalLayers"></a>

#### skyContext.showAdditionalLayers()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>showAdditionalLayers</code>](#Context+showAdditionalLayers)  
<a name="AbstractContext+hideAdditionalLayers"></a>

#### skyContext.hideAdditionalLayers()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>hideAdditionalLayers</code>](#Context+hideAdditionalLayers)  
<a name="AbstractContext+setBackgroundLayer"></a>

#### skyContext.setBackgroundLayer()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>setBackgroundLayer</code>](#Context+setBackgroundLayer)  
<a name="AbstractContext+setBackgroundLayerByID"></a>

#### skyContext.setBackgroundLayerByID()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>setBackgroundLayerByID</code>](#Context+setBackgroundLayerByID)  
<a name="AbstractContext+getAdditionalLayers"></a>

#### skyContext.getAdditionalLayers()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getAdditionalLayers</code>](#Context+getAdditionalLayers)  
<a name="AbstractContext+getRenderContext"></a>

#### skyContext.getRenderContext()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getRenderContext</code>](#Context+getRenderContext)  
<a name="AbstractContext+disbable"></a>

#### *skyContext.disbable()*
**Kind**: instance abstract method of [<code>SkyContext</code>](#module_Context.SkyContext)  
<a name="AbstractContext+enable"></a>

#### *skyContext.enable()*
**Kind**: instance abstract method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>enable</code>](#Context+enable)  
<a name="AbstractContext+setCompassVisible"></a>

#### *skyContext.setCompassVisible()*
**Kind**: instance abstract method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>setCompassVisible</code>](#Context+setCompassVisible)  
<a name="AbstractContext+getMode"></a>

#### skyContext.getMode()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getMode</code>](#Context+getMode)  
<a name="AbstractContext+setCoordinateSystem"></a>

#### *skyContext.setCoordinateSystem()*
**Kind**: instance abstract method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>setCoordinateSystem</code>](#Context+setCoordinateSystem)  
<a name="AbstractContext+getNavigation"></a>

#### skyContext.getNavigation()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getNavigation</code>](#Context+getNavigation)  
<a name="AbstractContext+getCoordinateSystem"></a>

#### skyContext.getCoordinateSystem()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>getCoordinateSystem</code>](#Context+getCoordinateSystem)  
<a name="AbstractContext+addAnimation"></a>

#### skyContext.addAnimation()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>addAnimation</code>](#Context+addAnimation)  
<a name="AbstractContext+removeAnimation"></a>

#### skyContext.removeAnimation()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>removeAnimation</code>](#Context+removeAnimation)  
<a name="AbstractContext+render"></a>

#### skyContext.render()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: <code>Context#render</code>  
<a name="AbstractContext+dispose"></a>

#### skyContext.dispose()
**Kind**: instance method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>dispose</code>](#Context+dispose)  
<a name="AbstractContext+destroy"></a>

#### *skyContext.destroy()*
**Kind**: instance abstract method of [<code>SkyContext</code>](#module_Context.SkyContext)  
**Implements**: [<code>destroy</code>](#Context+destroy)  
<a name="module_Crs"></a>

## Crs
A coordinate reference system is a coordinate system that is related to an object
by a [geodetic datum](#module_Crs.Geoide).
Mizar currently supports the following coordinates reference systems :
<table border="1">
    <tr>
        <td><img src="../doc/images/equatorial.png" width="200px"/></td>
        <td>[EquatorialCrs](#module_Crs.EquatorialCrs)</td>
        <td>Provides an equatorial coordinate reference system</td>
    </tr>
    <tr>
        <td><img src="../doc/images/galactic.png" width="200px"/></td>
        <td>[GalacticCrs](#module_Crs.GalacticCrs)</td>
        <td>Provides a galactic coordinate reference system</td>
    </tr>
    <tr>
        <td></td>
        <td>[Mars2000Crs](#module_Crs.Mars2000Crs)</td>
        <td>Provides a coordinate reference system base on the Mars geoide</td>
    </tr>
    <tr>
        <td><img src="../doc/images/earth.jpg" width="200px"/></td>
        <td>[WGS84Crs](#module_Crs.WGS84Crs)</td>
        <td>Provides a coordinate reference system base on the Earth geoide</td>
    </tr>
    <tr>
        <td></td>
        <td>[ProjectedCrs](#module_Crs.ProjectedCrs)</td>
        <td>Provides a projected coordinate reference system on a map</td>
    </tr>
</table>
<br/>
In addition to the classes, a [factory](#module_Crs.CoordinateSystemFactory) is available to help for creating
coordinate reference system. Once the coordinate reference system is created, the client can handle it by the use of its
[interface](#Crs).

**Implements**: [<code>Crs</code>](#Crs)  

* [Crs](#module_Crs)
    * [.CoordinateSystemFactory](#module_Crs.CoordinateSystemFactory)
        * [.create(options)](#module_Crs.CoordinateSystemFactory.create) ⇒ [<code>Crs</code>](#Crs)
    * [.EquatorialCrs](#module_Crs.EquatorialCrs) ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
        * [new EquatorialCrs(options)](#new_module_Crs.EquatorialCrs_new)
        * [.isFlat()](#AbstractCrs+isFlat)
        * [.getVerticalAt3D()](#AbstractCrs+getVerticalAt3D)
        * [.fromGeoTo3D()](#AbstractCrs+fromGeoTo3D)
        * [.from3DToGeo()](#AbstractCrs+from3DToGeo)
        * [.getLocalTransform()](#AbstractCrs+getLocalTransform)
        * [.getLHVTransform()](#AbstractCrs+getLHVTransform)
        * [.getSideVector()](#AbstractCrs+getSideVector)
        * [.getFrontVector()](#AbstractCrs+getFrontVector)
        * [.getUpVector()](#AbstractCrs+getUpVector)
        * *[.formatCoordinates()](#AbstractCrs+formatCoordinates)*
        * [.getGeoide()](#AbstractCrs+getGeoide)
        * [.getGeoideName()](#AbstractCrs+getGeoideName)
        * [.getType()](#AbstractCrs+getType)
        * [.getElevation()](#AbstractCrs+getElevation)
        * [.getWorldFrom3D()](#AbstractCrs+getWorldFrom3D)
        * [.get3DFromWorld()](#AbstractCrs+get3DFromWorld)
        * [.get3DFromWorldInCrs()](#AbstractCrs+get3DFromWorldInCrs)
        * [.getSexagesimalFromDeg()](#AbstractCrs+getSexagesimalFromDeg)
        * [.getDecimalDegFromSexagesimal()](#AbstractCrs+getDecimalDegFromSexagesimal)
        * [.convert()](#AbstractCrs+convert)
        * [.fromDegreesToHMS()](#AbstractCrs+fromDegreesToHMS)
        * [.fromDegreesToDMS()](#AbstractCrs+fromDegreesToDMS)
        * [._setupPosBeforeTrans()](#AbstractCrs+_setupPosBeforeTrans)
        * [._setupPosAfterTrans()](#AbstractCrs+_setupPosAfterTrans)
        * [.getGeoBound()](#AbstractCrs+getGeoBound)
    * [.GalacticCrs](#module_Crs.GalacticCrs) ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
        * [new GalacticCrs(options)](#new_module_Crs.GalacticCrs_new)
        * [.isFlat()](#AbstractCrs+isFlat)
        * [.getVerticalAt3D()](#AbstractCrs+getVerticalAt3D)
        * [.fromGeoTo3D()](#AbstractCrs+fromGeoTo3D)
        * [.from3DToGeo()](#AbstractCrs+from3DToGeo)
        * [.getLocalTransform()](#AbstractCrs+getLocalTransform)
        * [.getLHVTransform()](#AbstractCrs+getLHVTransform)
        * [.getSideVector()](#AbstractCrs+getSideVector)
        * [.getFrontVector()](#AbstractCrs+getFrontVector)
        * [.getUpVector()](#AbstractCrs+getUpVector)
        * *[.formatCoordinates()](#AbstractCrs+formatCoordinates)*
        * [.getGeoide()](#AbstractCrs+getGeoide)
        * [.getGeoideName()](#AbstractCrs+getGeoideName)
        * [.getType()](#AbstractCrs+getType)
        * [.getElevation()](#AbstractCrs+getElevation)
        * [.getWorldFrom3D()](#AbstractCrs+getWorldFrom3D)
        * [.get3DFromWorld()](#AbstractCrs+get3DFromWorld)
        * [.get3DFromWorldInCrs()](#AbstractCrs+get3DFromWorldInCrs)
        * [.getSexagesimalFromDeg()](#AbstractCrs+getSexagesimalFromDeg)
        * [.getDecimalDegFromSexagesimal()](#AbstractCrs+getDecimalDegFromSexagesimal)
        * [.convert()](#AbstractCrs+convert)
        * [.fromDegreesToHMS()](#AbstractCrs+fromDegreesToHMS)
        * [.fromDegreesToDMS()](#AbstractCrs+fromDegreesToDMS)
        * [._setupPosBeforeTrans()](#AbstractCrs+_setupPosBeforeTrans)
        * [._setupPosAfterTrans()](#AbstractCrs+_setupPosAfterTrans)
        * [.getGeoBound()](#AbstractCrs+getGeoBound)
    * [.Geoide](#module_Crs.Geoide)
        * [new Geoide(options)](#new_module_Crs.Geoide_new)
    * [.Mars2000Crs](#module_Crs.Mars2000Crs) ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
        * [new Mars2000Crs(options)](#new_module_Crs.Mars2000Crs_new)
        * [.isFlat()](#AbstractCrs+isFlat)
        * [.getVerticalAt3D()](#AbstractCrs+getVerticalAt3D)
        * [.fromGeoTo3D()](#AbstractCrs+fromGeoTo3D)
        * [.from3DToGeo()](#AbstractCrs+from3DToGeo)
        * [.getLocalTransform()](#AbstractCrs+getLocalTransform)
        * [.getLHVTransform()](#AbstractCrs+getLHVTransform)
        * [.getSideVector()](#AbstractCrs+getSideVector)
        * [.getFrontVector()](#AbstractCrs+getFrontVector)
        * [.getUpVector()](#AbstractCrs+getUpVector)
        * *[.formatCoordinates()](#AbstractCrs+formatCoordinates)*
        * [.getGeoide()](#AbstractCrs+getGeoide)
        * [.getGeoideName()](#AbstractCrs+getGeoideName)
        * [.getType()](#AbstractCrs+getType)
        * [.getElevation()](#AbstractCrs+getElevation)
        * [.getWorldFrom3D()](#AbstractCrs+getWorldFrom3D)
        * [.get3DFromWorld()](#AbstractCrs+get3DFromWorld)
        * [.get3DFromWorldInCrs()](#AbstractCrs+get3DFromWorldInCrs)
        * [.getSexagesimalFromDeg()](#AbstractCrs+getSexagesimalFromDeg)
        * [.getDecimalDegFromSexagesimal()](#AbstractCrs+getDecimalDegFromSexagesimal)
        * [.convert()](#AbstractCrs+convert)
        * [.fromDegreesToHMS()](#AbstractCrs+fromDegreesToHMS)
        * [.fromDegreesToDMS()](#AbstractCrs+fromDegreesToDMS)
        * [._setupPosBeforeTrans()](#AbstractCrs+_setupPosBeforeTrans)
        * [._setupPosAfterTrans()](#AbstractCrs+_setupPosAfterTrans)
        * [.getGeoBound()](#AbstractCrs+getGeoBound)
    * [.ProjectedCrs](#module_Crs.ProjectedCrs) ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
        * [new ProjectedCrs(cs, options)](#new_module_Crs.ProjectedCrs_new)
        * [.isFlat()](#AbstractCrs+isFlat)
        * [.getVerticalAt3D()](#AbstractCrs+getVerticalAt3D)
        * [.fromGeoTo3D()](#AbstractCrs+fromGeoTo3D)
        * [.from3DToGeo()](#AbstractCrs+from3DToGeo)
        * [.getLocalTransform()](#AbstractCrs+getLocalTransform)
        * [.getLHVTransform()](#AbstractCrs+getLHVTransform)
        * [.getSideVector()](#AbstractCrs+getSideVector)
        * [.getFrontVector()](#AbstractCrs+getFrontVector)
        * [.getUpVector()](#AbstractCrs+getUpVector)
        * *[.formatCoordinates()](#AbstractCrs+formatCoordinates)*
        * [.getGeoide()](#AbstractCrs+getGeoide)
        * [.getGeoideName()](#AbstractCrs+getGeoideName)
        * [.getType()](#AbstractCrs+getType)
        * [.getElevation()](#AbstractCrs+getElevation)
        * [.getWorldFrom3D()](#AbstractCrs+getWorldFrom3D)
        * [.get3DFromWorld()](#AbstractCrs+get3DFromWorld)
        * [.get3DFromWorldInCrs()](#AbstractCrs+get3DFromWorldInCrs)
        * [.getSexagesimalFromDeg()](#AbstractCrs+getSexagesimalFromDeg)
        * [.getDecimalDegFromSexagesimal()](#AbstractCrs+getDecimalDegFromSexagesimal)
        * [.convert()](#AbstractCrs+convert)
        * [.fromDegreesToHMS()](#AbstractCrs+fromDegreesToHMS)
        * [.fromDegreesToDMS()](#AbstractCrs+fromDegreesToDMS)
        * [._setupPosBeforeTrans()](#AbstractCrs+_setupPosBeforeTrans)
        * [._setupPosAfterTrans()](#AbstractCrs+_setupPosAfterTrans)
        * [.getGeoBound()](#AbstractCrs+getGeoBound)
    * [.WGS84Crs](#module_Crs.WGS84Crs) ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
        * [new WGS84Crs(options)](#new_module_Crs.WGS84Crs_new)
        * [.isFlat()](#AbstractCrs+isFlat)
        * [.getVerticalAt3D()](#AbstractCrs+getVerticalAt3D)
        * [.fromGeoTo3D()](#AbstractCrs+fromGeoTo3D)
        * [.from3DToGeo()](#AbstractCrs+from3DToGeo)
        * [.getLocalTransform()](#AbstractCrs+getLocalTransform)
        * [.getLHVTransform()](#AbstractCrs+getLHVTransform)
        * [.getSideVector()](#AbstractCrs+getSideVector)
        * [.getFrontVector()](#AbstractCrs+getFrontVector)
        * [.getUpVector()](#AbstractCrs+getUpVector)
        * *[.formatCoordinates()](#AbstractCrs+formatCoordinates)*
        * [.getGeoide()](#AbstractCrs+getGeoide)
        * [.getGeoideName()](#AbstractCrs+getGeoideName)
        * [.getType()](#AbstractCrs+getType)
        * [.getElevation()](#AbstractCrs+getElevation)
        * [.getWorldFrom3D()](#AbstractCrs+getWorldFrom3D)
        * [.get3DFromWorld()](#AbstractCrs+get3DFromWorld)
        * [.get3DFromWorldInCrs()](#AbstractCrs+get3DFromWorldInCrs)
        * [.getSexagesimalFromDeg()](#AbstractCrs+getSexagesimalFromDeg)
        * [.getDecimalDegFromSexagesimal()](#AbstractCrs+getDecimalDegFromSexagesimal)
        * [.convert()](#AbstractCrs+convert)
        * [.fromDegreesToHMS()](#AbstractCrs+fromDegreesToHMS)
        * [.fromDegreesToDMS()](#AbstractCrs+fromDegreesToDMS)
        * [._setupPosBeforeTrans()](#AbstractCrs+_setupPosBeforeTrans)
        * [._setupPosAfterTrans()](#AbstractCrs+_setupPosAfterTrans)
        * [.getGeoBound()](#AbstractCrs+getGeoBound)

<a name="module_Crs.CoordinateSystemFactory"></a>

### Crs.CoordinateSystemFactory
Factory to create a coordinate reference system

**Kind**: static class of [<code>Crs</code>](#module_Crs)  
<a name="module_Crs.CoordinateSystemFactory.create"></a>

#### CoordinateSystemFactory.create(options) ⇒ [<code>Crs</code>](#Crs)
Factory for CRS.

**Kind**: static method of [<code>CoordinateSystemFactory</code>](#module_Crs.CoordinateSystemFactory)  
**Returns**: [<code>Crs</code>](#Crs) - Object to handle CRS  
**Throws**:

- <code>ReferenceError</code> Will throw an error when options.geoideName is not defined
- <code>RangeError</code> Will throw an error when options.geoideName  is not part of [CRS](#CRS)
- <code>RangeError</code> Will throw an error when options.projectionName is not part of [PROJECTION](#PROJECTION)


| Param | Type | Description |
| --- | --- | --- |
| options | [<code>crsFactory</code>](#AbstractCrs.crsFactory) | Options to create a coordinate reference system |

<a name="module_Crs.EquatorialCrs"></a>

### Crs.EquatorialCrs ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
A system is a system in which a celestial object's position on the celestial
sphere is described in terms of its declination and right ascension, measured with respect to the celestial equator.
Declination and right ascension correspond directly to geographic latitude and longitude as projected outward onto
the celestial sphere. Declination is measured in degrees north or south of the celestial equator but right ascension
is measured in hours, minutes, and seconds eastward along the celestial equator from the point of the vernal equinox.
Because the celestial equator moves among the fixed stars with the precession of the Earth's poles, an object's
declination and right ascension change gradually over time, and coordinates in the equatorial system must be
specified for particular years.
<br/>
<i>source : equatorial coordinate system. Dictionary.com. The American Heritage® Science Dictionary.
Houghton Mifflin Company. http://www.dictionary.com/browse/equatorial-coordinate-system (accessed: March 5, 2017).</i>
<br/>
<img src="../doc/images/equatorial.png"/>
<br/>
EquatorialCrs is initialized with the following parameters :
<ul>
    <li>geoideName = Equatorial</li>
    <li>radius = 10.0</li>
    <li>realPlanetRadius = 1.0</li>
    <li>type = Sky</li>
    <li>geoBound = new GeoBound(0, -90, 360, 90)</li>
</ul>

**Kind**: static class of [<code>Crs</code>](#module_Crs)  
**Extends**: [<code>AbstractCrs</code>](#AbstractCrs)  
**See**: [Wikipedia](https://en.wikipedia.org/wiki/Equatorial_coordinate_system)  

* [.EquatorialCrs](#module_Crs.EquatorialCrs) ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
    * [new EquatorialCrs(options)](#new_module_Crs.EquatorialCrs_new)
    * [.isFlat()](#AbstractCrs+isFlat)
    * [.getVerticalAt3D()](#AbstractCrs+getVerticalAt3D)
    * [.fromGeoTo3D()](#AbstractCrs+fromGeoTo3D)
    * [.from3DToGeo()](#AbstractCrs+from3DToGeo)
    * [.getLocalTransform()](#AbstractCrs+getLocalTransform)
    * [.getLHVTransform()](#AbstractCrs+getLHVTransform)
    * [.getSideVector()](#AbstractCrs+getSideVector)
    * [.getFrontVector()](#AbstractCrs+getFrontVector)
    * [.getUpVector()](#AbstractCrs+getUpVector)
    * *[.formatCoordinates()](#AbstractCrs+formatCoordinates)*
    * [.getGeoide()](#AbstractCrs+getGeoide)
    * [.getGeoideName()](#AbstractCrs+getGeoideName)
    * [.getType()](#AbstractCrs+getType)
    * [.getElevation()](#AbstractCrs+getElevation)
    * [.getWorldFrom3D()](#AbstractCrs+getWorldFrom3D)
    * [.get3DFromWorld()](#AbstractCrs+get3DFromWorld)
    * [.get3DFromWorldInCrs()](#AbstractCrs+get3DFromWorldInCrs)
    * [.getSexagesimalFromDeg()](#AbstractCrs+getSexagesimalFromDeg)
    * [.getDecimalDegFromSexagesimal()](#AbstractCrs+getDecimalDegFromSexagesimal)
    * [.convert()](#AbstractCrs+convert)
    * [.fromDegreesToHMS()](#AbstractCrs+fromDegreesToHMS)
    * [.fromDegreesToDMS()](#AbstractCrs+fromDegreesToDMS)
    * [._setupPosBeforeTrans()](#AbstractCrs+_setupPosBeforeTrans)
    * [._setupPosAfterTrans()](#AbstractCrs+_setupPosAfterTrans)
    * [.getGeoBound()](#AbstractCrs+getGeoBound)

<a name="new_module_Crs.EquatorialCrs_new"></a>

#### new EquatorialCrs(options)

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | No option to give |

<a name="AbstractCrs+isFlat"></a>

#### equatorialCrs.isFlat()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>isFlat</code>](#Crs+isFlat)  
<a name="AbstractCrs+getVerticalAt3D"></a>

#### equatorialCrs.getVerticalAt3D()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getVerticalAt3D</code>](#Crs+getVerticalAt3D)  
<a name="AbstractCrs+fromGeoTo3D"></a>

#### equatorialCrs.fromGeoTo3D()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>fromGeoTo3D</code>](#Crs+fromGeoTo3D)  
<a name="AbstractCrs+from3DToGeo"></a>

#### equatorialCrs.from3DToGeo()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>from3DToGeo</code>](#Crs+from3DToGeo)  
<a name="AbstractCrs+getLocalTransform"></a>

#### equatorialCrs.getLocalTransform()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getLocalTransform</code>](#Crs+getLocalTransform)  
<a name="AbstractCrs+getLHVTransform"></a>

#### equatorialCrs.getLHVTransform()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getLHVTransform</code>](#Crs+getLHVTransform)  
<a name="AbstractCrs+getSideVector"></a>

#### equatorialCrs.getSideVector()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getSideVector</code>](#Crs+getSideVector)  
<a name="AbstractCrs+getFrontVector"></a>

#### equatorialCrs.getFrontVector()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getFrontVector</code>](#Crs+getFrontVector)  
<a name="AbstractCrs+getUpVector"></a>

#### equatorialCrs.getUpVector()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getUpVector</code>](#Crs+getUpVector)  
<a name="AbstractCrs+formatCoordinates"></a>

#### *equatorialCrs.formatCoordinates()*
**Kind**: instance abstract method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>formatCoordinates</code>](#Crs+formatCoordinates)  
<a name="AbstractCrs+getGeoide"></a>

#### equatorialCrs.getGeoide()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getGeoide</code>](#Crs+getGeoide)  
<a name="AbstractCrs+getGeoideName"></a>

#### equatorialCrs.getGeoideName()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getGeoideName</code>](#Crs+getGeoideName)  
<a name="AbstractCrs+getType"></a>

#### equatorialCrs.getType()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getType</code>](#Crs+getType)  
<a name="AbstractCrs+getElevation"></a>

#### equatorialCrs.getElevation()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getElevation</code>](#Crs+getElevation)  
<a name="AbstractCrs+getWorldFrom3D"></a>

#### equatorialCrs.getWorldFrom3D()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getWorldFrom3D</code>](#Crs+getWorldFrom3D)  
<a name="AbstractCrs+get3DFromWorld"></a>

#### equatorialCrs.get3DFromWorld()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>get3DFromWorld</code>](#Crs+get3DFromWorld)  
<a name="AbstractCrs+get3DFromWorldInCrs"></a>

#### equatorialCrs.get3DFromWorldInCrs()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>get3DFromWorldInCrs</code>](#Crs+get3DFromWorldInCrs)  
<a name="AbstractCrs+getSexagesimalFromDeg"></a>

#### equatorialCrs.getSexagesimalFromDeg()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getSexagesimalFromDeg</code>](#Crs+getSexagesimalFromDeg)  
<a name="AbstractCrs+getDecimalDegFromSexagesimal"></a>

#### equatorialCrs.getDecimalDegFromSexagesimal()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getDecimalDegFromSexagesimal</code>](#Crs+getDecimalDegFromSexagesimal)  
<a name="AbstractCrs+convert"></a>

#### equatorialCrs.convert()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>convert</code>](#Crs+convert)  
<a name="AbstractCrs+fromDegreesToHMS"></a>

#### equatorialCrs.fromDegreesToHMS()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>fromDegreesToHMS</code>](#Crs+fromDegreesToHMS)  
<a name="AbstractCrs+fromDegreesToDMS"></a>

#### equatorialCrs.fromDegreesToDMS()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>fromDegreesToDMS</code>](#Crs+fromDegreesToDMS)  
<a name="AbstractCrs+_setupPosBeforeTrans"></a>

#### equatorialCrs._setupPosBeforeTrans()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>_setupPosBeforeTrans</code>](#Crs+_setupPosBeforeTrans)  
**Bastract**:   
<a name="AbstractCrs+_setupPosAfterTrans"></a>

#### equatorialCrs._setupPosAfterTrans()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>_setupPosAfterTrans</code>](#Crs+_setupPosAfterTrans)  
**Bastract**:   
<a name="AbstractCrs+getGeoBound"></a>

#### equatorialCrs.getGeoBound()
**Kind**: instance method of [<code>EquatorialCrs</code>](#module_Crs.EquatorialCrs)  
**Implements**: [<code>getGeoBound</code>](#Crs+getGeoBound)  
<a name="module_Crs.GalacticCrs"></a>

### Crs.GalacticCrs ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
A system in which a celestial object's position on the celestial
sphere is described in relation to the structure of the Milky Way galaxy. An object's galactic longitude is measured
along the galactic equator, a great circle on the celestial sphere that follows the band of the Milky Way.
The galactic equator, also called the galactic circle, is inclined at an angle of approximately 62° to the
celestial equator; distances are measured along it beginning at a point in the constellation Sagittarius lying in
the direction of the Milky Way's nucleus. The galactic poles are the two points where a perpendicular line through
the middle of the plane of the galactic equator intersect the celestial sphere. An object's galactic latitude is
measured in degrees north or south of the galactic equator toward the galactic poles.
<br/>
<i>source : galactic coordinate system. Dictionary.com. The American Heritage® Science Dictionary.
Houghton Mifflin Company. http://www.dictionary.com/browse/galactic-coordinate-system (accessed: March 5, 2017).</i>
<br/>
<img src="../doc/images/galactic.png"/>
<br/>
GalacticCrs is initialized with the following parameters :
<ul>
    <li>geoideName = Galactic</li>
    <li>radius = 10.0</li>
    <li>realPlanetRadius = 1.0</li>
    <li>type = Sky</li>
    <li>geoBound = new GeoBound(0, -90, 360, 90)</li>
</ul>

**Kind**: static class of [<code>Crs</code>](#module_Crs)  
**Extends**: [<code>AbstractCrs</code>](#AbstractCrs)  
**See**: [Wikipedia](https://en.wikipedia.org/wiki/Galactic_coordinate_system)  

* [.GalacticCrs](#module_Crs.GalacticCrs) ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
    * [new GalacticCrs(options)](#new_module_Crs.GalacticCrs_new)
    * [.isFlat()](#AbstractCrs+isFlat)
    * [.getVerticalAt3D()](#AbstractCrs+getVerticalAt3D)
    * [.fromGeoTo3D()](#AbstractCrs+fromGeoTo3D)
    * [.from3DToGeo()](#AbstractCrs+from3DToGeo)
    * [.getLocalTransform()](#AbstractCrs+getLocalTransform)
    * [.getLHVTransform()](#AbstractCrs+getLHVTransform)
    * [.getSideVector()](#AbstractCrs+getSideVector)
    * [.getFrontVector()](#AbstractCrs+getFrontVector)
    * [.getUpVector()](#AbstractCrs+getUpVector)
    * *[.formatCoordinates()](#AbstractCrs+formatCoordinates)*
    * [.getGeoide()](#AbstractCrs+getGeoide)
    * [.getGeoideName()](#AbstractCrs+getGeoideName)
    * [.getType()](#AbstractCrs+getType)
    * [.getElevation()](#AbstractCrs+getElevation)
    * [.getWorldFrom3D()](#AbstractCrs+getWorldFrom3D)
    * [.get3DFromWorld()](#AbstractCrs+get3DFromWorld)
    * [.get3DFromWorldInCrs()](#AbstractCrs+get3DFromWorldInCrs)
    * [.getSexagesimalFromDeg()](#AbstractCrs+getSexagesimalFromDeg)
    * [.getDecimalDegFromSexagesimal()](#AbstractCrs+getDecimalDegFromSexagesimal)
    * [.convert()](#AbstractCrs+convert)
    * [.fromDegreesToHMS()](#AbstractCrs+fromDegreesToHMS)
    * [.fromDegreesToDMS()](#AbstractCrs+fromDegreesToDMS)
    * [._setupPosBeforeTrans()](#AbstractCrs+_setupPosBeforeTrans)
    * [._setupPosAfterTrans()](#AbstractCrs+_setupPosAfterTrans)
    * [.getGeoBound()](#AbstractCrs+getGeoBound)

<a name="new_module_Crs.GalacticCrs_new"></a>

#### new GalacticCrs(options)

| Param | Description |
| --- | --- |
| options | no option to give. |

<a name="AbstractCrs+isFlat"></a>

#### galacticCrs.isFlat()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>isFlat</code>](#Crs+isFlat)  
<a name="AbstractCrs+getVerticalAt3D"></a>

#### galacticCrs.getVerticalAt3D()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getVerticalAt3D</code>](#Crs+getVerticalAt3D)  
<a name="AbstractCrs+fromGeoTo3D"></a>

#### galacticCrs.fromGeoTo3D()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>fromGeoTo3D</code>](#Crs+fromGeoTo3D)  
<a name="AbstractCrs+from3DToGeo"></a>

#### galacticCrs.from3DToGeo()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>from3DToGeo</code>](#Crs+from3DToGeo)  
<a name="AbstractCrs+getLocalTransform"></a>

#### galacticCrs.getLocalTransform()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getLocalTransform</code>](#Crs+getLocalTransform)  
<a name="AbstractCrs+getLHVTransform"></a>

#### galacticCrs.getLHVTransform()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getLHVTransform</code>](#Crs+getLHVTransform)  
<a name="AbstractCrs+getSideVector"></a>

#### galacticCrs.getSideVector()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getSideVector</code>](#Crs+getSideVector)  
<a name="AbstractCrs+getFrontVector"></a>

#### galacticCrs.getFrontVector()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getFrontVector</code>](#Crs+getFrontVector)  
<a name="AbstractCrs+getUpVector"></a>

#### galacticCrs.getUpVector()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getUpVector</code>](#Crs+getUpVector)  
<a name="AbstractCrs+formatCoordinates"></a>

#### *galacticCrs.formatCoordinates()*
**Kind**: instance abstract method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>formatCoordinates</code>](#Crs+formatCoordinates)  
<a name="AbstractCrs+getGeoide"></a>

#### galacticCrs.getGeoide()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getGeoide</code>](#Crs+getGeoide)  
<a name="AbstractCrs+getGeoideName"></a>

#### galacticCrs.getGeoideName()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getGeoideName</code>](#Crs+getGeoideName)  
<a name="AbstractCrs+getType"></a>

#### galacticCrs.getType()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getType</code>](#Crs+getType)  
<a name="AbstractCrs+getElevation"></a>

#### galacticCrs.getElevation()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getElevation</code>](#Crs+getElevation)  
<a name="AbstractCrs+getWorldFrom3D"></a>

#### galacticCrs.getWorldFrom3D()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getWorldFrom3D</code>](#Crs+getWorldFrom3D)  
<a name="AbstractCrs+get3DFromWorld"></a>

#### galacticCrs.get3DFromWorld()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>get3DFromWorld</code>](#Crs+get3DFromWorld)  
<a name="AbstractCrs+get3DFromWorldInCrs"></a>

#### galacticCrs.get3DFromWorldInCrs()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>get3DFromWorldInCrs</code>](#Crs+get3DFromWorldInCrs)  
<a name="AbstractCrs+getSexagesimalFromDeg"></a>

#### galacticCrs.getSexagesimalFromDeg()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getSexagesimalFromDeg</code>](#Crs+getSexagesimalFromDeg)  
<a name="AbstractCrs+getDecimalDegFromSexagesimal"></a>

#### galacticCrs.getDecimalDegFromSexagesimal()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getDecimalDegFromSexagesimal</code>](#Crs+getDecimalDegFromSexagesimal)  
<a name="AbstractCrs+convert"></a>

#### galacticCrs.convert()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>convert</code>](#Crs+convert)  
<a name="AbstractCrs+fromDegreesToHMS"></a>

#### galacticCrs.fromDegreesToHMS()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>fromDegreesToHMS</code>](#Crs+fromDegreesToHMS)  
<a name="AbstractCrs+fromDegreesToDMS"></a>

#### galacticCrs.fromDegreesToDMS()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>fromDegreesToDMS</code>](#Crs+fromDegreesToDMS)  
<a name="AbstractCrs+_setupPosBeforeTrans"></a>

#### galacticCrs._setupPosBeforeTrans()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>_setupPosBeforeTrans</code>](#Crs+_setupPosBeforeTrans)  
**Bastract**:   
<a name="AbstractCrs+_setupPosAfterTrans"></a>

#### galacticCrs._setupPosAfterTrans()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>_setupPosAfterTrans</code>](#Crs+_setupPosAfterTrans)  
**Bastract**:   
<a name="AbstractCrs+getGeoBound"></a>

#### galacticCrs.getGeoBound()
**Kind**: instance method of [<code>GalacticCrs</code>](#module_Crs.GalacticCrs)  
**Implements**: [<code>getGeoBound</code>](#Crs+getGeoBound)  
<a name="module_Crs.Geoide"></a>

### Crs.Geoide
Geodetic datum is a set of parameters that define the position of the origin, the scale, and the orientation of a
coordinate system in relationship with the planet.

**Kind**: static class of [<code>Crs</code>](#module_Crs)  
**Todo**

- [ ] add flattening parameter

<a name="new_module_Crs.Geoide_new"></a>

#### new Geoide(options)
**Throws**:

- <code>ReferenceError</code> Will throw an error when options.realPlanetRadius or options.radius are not defined


| Param | Type | Description |
| --- | --- | --- |
| options | [<code>geoide_configuration</code>](#AbstractCrs.geoide_configuration) | Options for Geoide |

<a name="module_Crs.Mars2000Crs"></a>

### Crs.Mars2000Crs ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
Mars 2000 coordinate Reference System is a coordinate system using the Mars geoide and in which the
planetographic longitude increases to the east. The planetographic latitude is measured in degrees north or south
of the Mars equator.
<br/>
Mars2000Crs is initialized with the following parameters :
<ul>
    <li>geoideName = IAU2000:49901</li>
    <li>radius = 10.0</li>
    <li>realPlanetRadius = 1</li>
    <li>type = Planet</li>
    <li>geoBound = new GeoBound(-180, -90, 180, 90)</li>
</ul>

**Kind**: static class of [<code>Crs</code>](#module_Crs)  
**Extends**: [<code>AbstractCrs</code>](#AbstractCrs)  

* [.Mars2000Crs](#module_Crs.Mars2000Crs) ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
    * [new Mars2000Crs(options)](#new_module_Crs.Mars2000Crs_new)
    * [.isFlat()](#AbstractCrs+isFlat)
    * [.getVerticalAt3D()](#AbstractCrs+getVerticalAt3D)
    * [.fromGeoTo3D()](#AbstractCrs+fromGeoTo3D)
    * [.from3DToGeo()](#AbstractCrs+from3DToGeo)
    * [.getLocalTransform()](#AbstractCrs+getLocalTransform)
    * [.getLHVTransform()](#AbstractCrs+getLHVTransform)
    * [.getSideVector()](#AbstractCrs+getSideVector)
    * [.getFrontVector()](#AbstractCrs+getFrontVector)
    * [.getUpVector()](#AbstractCrs+getUpVector)
    * *[.formatCoordinates()](#AbstractCrs+formatCoordinates)*
    * [.getGeoide()](#AbstractCrs+getGeoide)
    * [.getGeoideName()](#AbstractCrs+getGeoideName)
    * [.getType()](#AbstractCrs+getType)
    * [.getElevation()](#AbstractCrs+getElevation)
    * [.getWorldFrom3D()](#AbstractCrs+getWorldFrom3D)
    * [.get3DFromWorld()](#AbstractCrs+get3DFromWorld)
    * [.get3DFromWorldInCrs()](#AbstractCrs+get3DFromWorldInCrs)
    * [.getSexagesimalFromDeg()](#AbstractCrs+getSexagesimalFromDeg)
    * [.getDecimalDegFromSexagesimal()](#AbstractCrs+getDecimalDegFromSexagesimal)
    * [.convert()](#AbstractCrs+convert)
    * [.fromDegreesToHMS()](#AbstractCrs+fromDegreesToHMS)
    * [.fromDegreesToDMS()](#AbstractCrs+fromDegreesToDMS)
    * [._setupPosBeforeTrans()](#AbstractCrs+_setupPosBeforeTrans)
    * [._setupPosAfterTrans()](#AbstractCrs+_setupPosAfterTrans)
    * [.getGeoBound()](#AbstractCrs+getGeoBound)

<a name="new_module_Crs.Mars2000Crs_new"></a>

#### new Mars2000Crs(options)

| Param | Description |
| --- | --- |
| options | No option to give. |

<a name="AbstractCrs+isFlat"></a>

#### mars2000Crs.isFlat()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>isFlat</code>](#Crs+isFlat)  
<a name="AbstractCrs+getVerticalAt3D"></a>

#### mars2000Crs.getVerticalAt3D()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getVerticalAt3D</code>](#Crs+getVerticalAt3D)  
<a name="AbstractCrs+fromGeoTo3D"></a>

#### mars2000Crs.fromGeoTo3D()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>fromGeoTo3D</code>](#Crs+fromGeoTo3D)  
<a name="AbstractCrs+from3DToGeo"></a>

#### mars2000Crs.from3DToGeo()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>from3DToGeo</code>](#Crs+from3DToGeo)  
<a name="AbstractCrs+getLocalTransform"></a>

#### mars2000Crs.getLocalTransform()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getLocalTransform</code>](#Crs+getLocalTransform)  
<a name="AbstractCrs+getLHVTransform"></a>

#### mars2000Crs.getLHVTransform()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getLHVTransform</code>](#Crs+getLHVTransform)  
<a name="AbstractCrs+getSideVector"></a>

#### mars2000Crs.getSideVector()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getSideVector</code>](#Crs+getSideVector)  
<a name="AbstractCrs+getFrontVector"></a>

#### mars2000Crs.getFrontVector()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getFrontVector</code>](#Crs+getFrontVector)  
<a name="AbstractCrs+getUpVector"></a>

#### mars2000Crs.getUpVector()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getUpVector</code>](#Crs+getUpVector)  
<a name="AbstractCrs+formatCoordinates"></a>

#### *mars2000Crs.formatCoordinates()*
**Kind**: instance abstract method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>formatCoordinates</code>](#Crs+formatCoordinates)  
<a name="AbstractCrs+getGeoide"></a>

#### mars2000Crs.getGeoide()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getGeoide</code>](#Crs+getGeoide)  
<a name="AbstractCrs+getGeoideName"></a>

#### mars2000Crs.getGeoideName()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getGeoideName</code>](#Crs+getGeoideName)  
<a name="AbstractCrs+getType"></a>

#### mars2000Crs.getType()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getType</code>](#Crs+getType)  
<a name="AbstractCrs+getElevation"></a>

#### mars2000Crs.getElevation()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getElevation</code>](#Crs+getElevation)  
<a name="AbstractCrs+getWorldFrom3D"></a>

#### mars2000Crs.getWorldFrom3D()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getWorldFrom3D</code>](#Crs+getWorldFrom3D)  
<a name="AbstractCrs+get3DFromWorld"></a>

#### mars2000Crs.get3DFromWorld()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>get3DFromWorld</code>](#Crs+get3DFromWorld)  
<a name="AbstractCrs+get3DFromWorldInCrs"></a>

#### mars2000Crs.get3DFromWorldInCrs()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>get3DFromWorldInCrs</code>](#Crs+get3DFromWorldInCrs)  
<a name="AbstractCrs+getSexagesimalFromDeg"></a>

#### mars2000Crs.getSexagesimalFromDeg()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getSexagesimalFromDeg</code>](#Crs+getSexagesimalFromDeg)  
<a name="AbstractCrs+getDecimalDegFromSexagesimal"></a>

#### mars2000Crs.getDecimalDegFromSexagesimal()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getDecimalDegFromSexagesimal</code>](#Crs+getDecimalDegFromSexagesimal)  
<a name="AbstractCrs+convert"></a>

#### mars2000Crs.convert()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>convert</code>](#Crs+convert)  
<a name="AbstractCrs+fromDegreesToHMS"></a>

#### mars2000Crs.fromDegreesToHMS()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>fromDegreesToHMS</code>](#Crs+fromDegreesToHMS)  
<a name="AbstractCrs+fromDegreesToDMS"></a>

#### mars2000Crs.fromDegreesToDMS()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>fromDegreesToDMS</code>](#Crs+fromDegreesToDMS)  
<a name="AbstractCrs+_setupPosBeforeTrans"></a>

#### mars2000Crs._setupPosBeforeTrans()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>_setupPosBeforeTrans</code>](#Crs+_setupPosBeforeTrans)  
**Bastract**:   
<a name="AbstractCrs+_setupPosAfterTrans"></a>

#### mars2000Crs._setupPosAfterTrans()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>_setupPosAfterTrans</code>](#Crs+_setupPosAfterTrans)  
**Bastract**:   
<a name="AbstractCrs+getGeoBound"></a>

#### mars2000Crs.getGeoBound()
**Kind**: instance method of [<code>Mars2000Crs</code>](#module_Crs.Mars2000Crs)  
**Implements**: [<code>getGeoBound</code>](#Crs+getGeoBound)  
<a name="module_Crs.ProjectedCrs"></a>

### Crs.ProjectedCrs ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
A coordinate reference system projected on a 2D map.

**Kind**: static class of [<code>Crs</code>](#module_Crs)  
**Extends**: [<code>AbstractCrs</code>](#AbstractCrs)  

* [.ProjectedCrs](#module_Crs.ProjectedCrs) ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
    * [new ProjectedCrs(cs, options)](#new_module_Crs.ProjectedCrs_new)
    * [.isFlat()](#AbstractCrs+isFlat)
    * [.getVerticalAt3D()](#AbstractCrs+getVerticalAt3D)
    * [.fromGeoTo3D()](#AbstractCrs+fromGeoTo3D)
    * [.from3DToGeo()](#AbstractCrs+from3DToGeo)
    * [.getLocalTransform()](#AbstractCrs+getLocalTransform)
    * [.getLHVTransform()](#AbstractCrs+getLHVTransform)
    * [.getSideVector()](#AbstractCrs+getSideVector)
    * [.getFrontVector()](#AbstractCrs+getFrontVector)
    * [.getUpVector()](#AbstractCrs+getUpVector)
    * *[.formatCoordinates()](#AbstractCrs+formatCoordinates)*
    * [.getGeoide()](#AbstractCrs+getGeoide)
    * [.getGeoideName()](#AbstractCrs+getGeoideName)
    * [.getType()](#AbstractCrs+getType)
    * [.getElevation()](#AbstractCrs+getElevation)
    * [.getWorldFrom3D()](#AbstractCrs+getWorldFrom3D)
    * [.get3DFromWorld()](#AbstractCrs+get3DFromWorld)
    * [.get3DFromWorldInCrs()](#AbstractCrs+get3DFromWorldInCrs)
    * [.getSexagesimalFromDeg()](#AbstractCrs+getSexagesimalFromDeg)
    * [.getDecimalDegFromSexagesimal()](#AbstractCrs+getDecimalDegFromSexagesimal)
    * [.convert()](#AbstractCrs+convert)
    * [.fromDegreesToHMS()](#AbstractCrs+fromDegreesToHMS)
    * [.fromDegreesToDMS()](#AbstractCrs+fromDegreesToDMS)
    * [._setupPosBeforeTrans()](#AbstractCrs+_setupPosBeforeTrans)
    * [._setupPosAfterTrans()](#AbstractCrs+_setupPosAfterTrans)
    * [.getGeoBound()](#AbstractCrs+getGeoBound)

<a name="new_module_Crs.ProjectedCrs_new"></a>

#### new ProjectedCrs(cs, options)
**Throws**:

- <code>ReferenceError</code> Will throw when options.projectionName is not defined
- <code>RangeError</code> Will throw when options.projectionName is not part of [PROJECTION](#PROJECTION)


| Param | Type | Description |
| --- | --- | --- |
| cs | [<code>Crs</code>](#Crs) | coordinate reference system |
| options | [<code>configuration</code>](#AbstractProjection.configuration) \| [<code>azimuth_configuration</code>](#AbstractProjection.azimuth_configuration) \| [<code>mercator_configuration</code>](#AbstractProjection.mercator_configuration) | projection configuration |

<a name="AbstractCrs+isFlat"></a>

#### projectedCrs.isFlat()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>isFlat</code>](#Crs+isFlat)  
<a name="AbstractCrs+getVerticalAt3D"></a>

#### projectedCrs.getVerticalAt3D()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getVerticalAt3D</code>](#Crs+getVerticalAt3D)  
<a name="AbstractCrs+fromGeoTo3D"></a>

#### projectedCrs.fromGeoTo3D()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>fromGeoTo3D</code>](#Crs+fromGeoTo3D)  
<a name="AbstractCrs+from3DToGeo"></a>

#### projectedCrs.from3DToGeo()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>from3DToGeo</code>](#Crs+from3DToGeo)  
<a name="AbstractCrs+getLocalTransform"></a>

#### projectedCrs.getLocalTransform()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getLocalTransform</code>](#Crs+getLocalTransform)  
<a name="AbstractCrs+getLHVTransform"></a>

#### projectedCrs.getLHVTransform()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getLHVTransform</code>](#Crs+getLHVTransform)  
<a name="AbstractCrs+getSideVector"></a>

#### projectedCrs.getSideVector()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getSideVector</code>](#Crs+getSideVector)  
<a name="AbstractCrs+getFrontVector"></a>

#### projectedCrs.getFrontVector()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getFrontVector</code>](#Crs+getFrontVector)  
<a name="AbstractCrs+getUpVector"></a>

#### projectedCrs.getUpVector()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getUpVector</code>](#Crs+getUpVector)  
<a name="AbstractCrs+formatCoordinates"></a>

#### *projectedCrs.formatCoordinates()*
**Kind**: instance abstract method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>formatCoordinates</code>](#Crs+formatCoordinates)  
<a name="AbstractCrs+getGeoide"></a>

#### projectedCrs.getGeoide()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getGeoide</code>](#Crs+getGeoide)  
<a name="AbstractCrs+getGeoideName"></a>

#### projectedCrs.getGeoideName()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getGeoideName</code>](#Crs+getGeoideName)  
<a name="AbstractCrs+getType"></a>

#### projectedCrs.getType()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getType</code>](#Crs+getType)  
<a name="AbstractCrs+getElevation"></a>

#### projectedCrs.getElevation()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getElevation</code>](#Crs+getElevation)  
<a name="AbstractCrs+getWorldFrom3D"></a>

#### projectedCrs.getWorldFrom3D()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getWorldFrom3D</code>](#Crs+getWorldFrom3D)  
<a name="AbstractCrs+get3DFromWorld"></a>

#### projectedCrs.get3DFromWorld()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>get3DFromWorld</code>](#Crs+get3DFromWorld)  
<a name="AbstractCrs+get3DFromWorldInCrs"></a>

#### projectedCrs.get3DFromWorldInCrs()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>get3DFromWorldInCrs</code>](#Crs+get3DFromWorldInCrs)  
<a name="AbstractCrs+getSexagesimalFromDeg"></a>

#### projectedCrs.getSexagesimalFromDeg()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getSexagesimalFromDeg</code>](#Crs+getSexagesimalFromDeg)  
<a name="AbstractCrs+getDecimalDegFromSexagesimal"></a>

#### projectedCrs.getDecimalDegFromSexagesimal()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getDecimalDegFromSexagesimal</code>](#Crs+getDecimalDegFromSexagesimal)  
<a name="AbstractCrs+convert"></a>

#### projectedCrs.convert()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>convert</code>](#Crs+convert)  
<a name="AbstractCrs+fromDegreesToHMS"></a>

#### projectedCrs.fromDegreesToHMS()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>fromDegreesToHMS</code>](#Crs+fromDegreesToHMS)  
<a name="AbstractCrs+fromDegreesToDMS"></a>

#### projectedCrs.fromDegreesToDMS()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>fromDegreesToDMS</code>](#Crs+fromDegreesToDMS)  
<a name="AbstractCrs+_setupPosBeforeTrans"></a>

#### projectedCrs._setupPosBeforeTrans()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>_setupPosBeforeTrans</code>](#Crs+_setupPosBeforeTrans)  
**Bastract**:   
<a name="AbstractCrs+_setupPosAfterTrans"></a>

#### projectedCrs._setupPosAfterTrans()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>_setupPosAfterTrans</code>](#Crs+_setupPosAfterTrans)  
**Bastract**:   
<a name="AbstractCrs+getGeoBound"></a>

#### projectedCrs.getGeoBound()
**Kind**: instance method of [<code>ProjectedCrs</code>](#module_Crs.ProjectedCrs)  
**Implements**: [<code>getGeoBound</code>](#Crs+getGeoBound)  
<a name="module_Crs.WGS84Crs"></a>

### Crs.WGS84Crs ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
WGS84 coordinate Reference System is a coordinate system using the Earth geoide and in which the
geographic longitude increases to the east. The geographic latitude is measured in degrees north or south
of the Earth equator.
<br/>
<img src="../doc/images/earth.jpg" width="200px"/>
<br/>
WGS84Crs is initialized with the following parameters :
<ul>
    <li>geoideName = EPSG:4326</li>
    <li>radius = 1</li>
    <li>realPlanetRadius = 6378137 meters</li>
    <li>type = Planet</li>
    <li>geoBound = new GeoBound(-180, -90, 180, 90)</li>
</ul>

**Kind**: static class of [<code>Crs</code>](#module_Crs)  
**Extends**: [<code>AbstractCrs</code>](#AbstractCrs)  

* [.WGS84Crs](#module_Crs.WGS84Crs) ⇐ [<code>AbstractCrs</code>](#AbstractCrs)
    * [new WGS84Crs(options)](#new_module_Crs.WGS84Crs_new)
    * [.isFlat()](#AbstractCrs+isFlat)
    * [.getVerticalAt3D()](#AbstractCrs+getVerticalAt3D)
    * [.fromGeoTo3D()](#AbstractCrs+fromGeoTo3D)
    * [.from3DToGeo()](#AbstractCrs+from3DToGeo)
    * [.getLocalTransform()](#AbstractCrs+getLocalTransform)
    * [.getLHVTransform()](#AbstractCrs+getLHVTransform)
    * [.getSideVector()](#AbstractCrs+getSideVector)
    * [.getFrontVector()](#AbstractCrs+getFrontVector)
    * [.getUpVector()](#AbstractCrs+getUpVector)
    * *[.formatCoordinates()](#AbstractCrs+formatCoordinates)*
    * [.getGeoide()](#AbstractCrs+getGeoide)
    * [.getGeoideName()](#AbstractCrs+getGeoideName)
    * [.getType()](#AbstractCrs+getType)
    * [.getElevation()](#AbstractCrs+getElevation)
    * [.getWorldFrom3D()](#AbstractCrs+getWorldFrom3D)
    * [.get3DFromWorld()](#AbstractCrs+get3DFromWorld)
    * [.get3DFromWorldInCrs()](#AbstractCrs+get3DFromWorldInCrs)
    * [.getSexagesimalFromDeg()](#AbstractCrs+getSexagesimalFromDeg)
    * [.getDecimalDegFromSexagesimal()](#AbstractCrs+getDecimalDegFromSexagesimal)
    * [.convert()](#AbstractCrs+convert)
    * [.fromDegreesToHMS()](#AbstractCrs+fromDegreesToHMS)
    * [.fromDegreesToDMS()](#AbstractCrs+fromDegreesToDMS)
    * [._setupPosBeforeTrans()](#AbstractCrs+_setupPosBeforeTrans)
    * [._setupPosAfterTrans()](#AbstractCrs+_setupPosAfterTrans)
    * [.getGeoBound()](#AbstractCrs+getGeoBound)

<a name="new_module_Crs.WGS84Crs_new"></a>

#### new WGS84Crs(options)

| Param | Description |
| --- | --- |
| options | No option to give. |

<a name="AbstractCrs+isFlat"></a>

#### wgS84Crs.isFlat()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>isFlat</code>](#Crs+isFlat)  
<a name="AbstractCrs+getVerticalAt3D"></a>

#### wgS84Crs.getVerticalAt3D()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getVerticalAt3D</code>](#Crs+getVerticalAt3D)  
<a name="AbstractCrs+fromGeoTo3D"></a>

#### wgS84Crs.fromGeoTo3D()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>fromGeoTo3D</code>](#Crs+fromGeoTo3D)  
<a name="AbstractCrs+from3DToGeo"></a>

#### wgS84Crs.from3DToGeo()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>from3DToGeo</code>](#Crs+from3DToGeo)  
<a name="AbstractCrs+getLocalTransform"></a>

#### wgS84Crs.getLocalTransform()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getLocalTransform</code>](#Crs+getLocalTransform)  
<a name="AbstractCrs+getLHVTransform"></a>

#### wgS84Crs.getLHVTransform()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getLHVTransform</code>](#Crs+getLHVTransform)  
<a name="AbstractCrs+getSideVector"></a>

#### wgS84Crs.getSideVector()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getSideVector</code>](#Crs+getSideVector)  
<a name="AbstractCrs+getFrontVector"></a>

#### wgS84Crs.getFrontVector()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getFrontVector</code>](#Crs+getFrontVector)  
<a name="AbstractCrs+getUpVector"></a>

#### wgS84Crs.getUpVector()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getUpVector</code>](#Crs+getUpVector)  
<a name="AbstractCrs+formatCoordinates"></a>

#### *wgS84Crs.formatCoordinates()*
**Kind**: instance abstract method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>formatCoordinates</code>](#Crs+formatCoordinates)  
<a name="AbstractCrs+getGeoide"></a>

#### wgS84Crs.getGeoide()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getGeoide</code>](#Crs+getGeoide)  
<a name="AbstractCrs+getGeoideName"></a>

#### wgS84Crs.getGeoideName()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getGeoideName</code>](#Crs+getGeoideName)  
<a name="AbstractCrs+getType"></a>

#### wgS84Crs.getType()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getType</code>](#Crs+getType)  
<a name="AbstractCrs+getElevation"></a>

#### wgS84Crs.getElevation()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getElevation</code>](#Crs+getElevation)  
<a name="AbstractCrs+getWorldFrom3D"></a>

#### wgS84Crs.getWorldFrom3D()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getWorldFrom3D</code>](#Crs+getWorldFrom3D)  
<a name="AbstractCrs+get3DFromWorld"></a>

#### wgS84Crs.get3DFromWorld()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>get3DFromWorld</code>](#Crs+get3DFromWorld)  
<a name="AbstractCrs+get3DFromWorldInCrs"></a>

#### wgS84Crs.get3DFromWorldInCrs()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>get3DFromWorldInCrs</code>](#Crs+get3DFromWorldInCrs)  
<a name="AbstractCrs+getSexagesimalFromDeg"></a>

#### wgS84Crs.getSexagesimalFromDeg()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getSexagesimalFromDeg</code>](#Crs+getSexagesimalFromDeg)  
<a name="AbstractCrs+getDecimalDegFromSexagesimal"></a>

#### wgS84Crs.getDecimalDegFromSexagesimal()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getDecimalDegFromSexagesimal</code>](#Crs+getDecimalDegFromSexagesimal)  
<a name="AbstractCrs+convert"></a>

#### wgS84Crs.convert()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>convert</code>](#Crs+convert)  
<a name="AbstractCrs+fromDegreesToHMS"></a>

#### wgS84Crs.fromDegreesToHMS()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>fromDegreesToHMS</code>](#Crs+fromDegreesToHMS)  
<a name="AbstractCrs+fromDegreesToDMS"></a>

#### wgS84Crs.fromDegreesToDMS()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>fromDegreesToDMS</code>](#Crs+fromDegreesToDMS)  
<a name="AbstractCrs+_setupPosBeforeTrans"></a>

#### wgS84Crs._setupPosBeforeTrans()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>_setupPosBeforeTrans</code>](#Crs+_setupPosBeforeTrans)  
**Bastract**:   
<a name="AbstractCrs+_setupPosAfterTrans"></a>

#### wgS84Crs._setupPosAfterTrans()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>_setupPosAfterTrans</code>](#Crs+_setupPosAfterTrans)  
**Bastract**:   
<a name="AbstractCrs+getGeoBound"></a>

#### wgS84Crs.getGeoBound()
**Kind**: instance method of [<code>WGS84Crs</code>](#module_Crs.WGS84Crs)  
**Implements**: [<code>getGeoBound</code>](#Crs+getGeoBound)  
<a name="module_Globe"></a>

## Globe
Provides classes for handling a globe.
<p>
The different possible globes in MIZAR are :
<ul>
    <li>a sky</li>
    <li>a planet</li>
</ul>
<p>
A sky is a globe where the camera is located in it whereas the planet is a globe where the camera
is located outside.
<br/>
In addition to the classes, a [factory](#module_Globe.GlobeFactory) is available to help for creating globe.
Once the globe is created, the client can handle it by the use of its [interface](#Globe).

**Implements**: [<code>Globe</code>](#Globe)  

* [Globe](#module_Globe)
    * [.GlobeFactory](#module_Globe.GlobeFactory)
        * [.create(type, options)](#module_Globe.GlobeFactory.create) ⇒ [<code>Globe</code>](#Globe)
    * [.Planet](#module_Globe.Planet) ⇐ [<code>AbstractGlobe</code>](#AbstractGlobe)
        * [new Planet(options)](#new_module_Globe.Planet_new)
        * [.getType()](#AbstractGlobe+getType)
        * [.isSky()](#AbstractGlobe+isSky)
        * [.dispose()](#AbstractGlobe+dispose)
        * [.destroy()](#AbstractGlobe+destroy)
        * [.refresh()](#AbstractGlobe+refresh)
        * *[.setBaseImagery()](#AbstractGlobe+setBaseImagery)*
        * *[.getBaseElevation()](#AbstractGlobe+getBaseElevation)*
        * [.addLayer()](#AbstractGlobe+addLayer)
        * [.removeLayer()](#AbstractGlobe+removeLayer)
        * [.addAnimation()](#AbstractGlobe+addAnimation)
        * [.removeAnimation()](#AbstractGlobe+removeAnimation)
        * *[.getElevation()](#AbstractGlobe+getElevation)*
        * [.getViewportGeoBound()](#AbstractGlobe+getViewportGeoBound)
        * [.getLonLatFromPixel()](#AbstractGlobe+getLonLatFromPixel)
        * [.getPixelFromLonLat()](#AbstractGlobe+getPixelFromLonLat)
        * *[.render()](#AbstractGlobe+render)*
        * [.setCoordinateSystem()](#AbstractGlobe+setCoordinateSystem)
        * [.getCoordinateSystem()](#AbstractGlobe+getCoordinateSystem)
        * [.getRenderStats()](#AbstractGlobe+getRenderStats)
        * [.getRenderContext()](#AbstractGlobe+getRenderContext)
        * [.setRenderContext()](#AbstractGlobe+setRenderContext)
        * [.getTileManager()](#AbstractGlobe+getTileManager)
        * [.isEnabled()](#AbstractGlobe+isEnabled)
    * [.Sky](#module_Globe.Sky) ⇐ [<code>AbstractGlobe</code>](#AbstractGlobe)
        * [new Sky(options)](#new_module_Globe.Sky_new)
        * [.getType()](#AbstractGlobe+getType)
        * [.isSky()](#AbstractGlobe+isSky)
        * [.dispose()](#AbstractGlobe+dispose)
        * [.destroy()](#AbstractGlobe+destroy)
        * [.refresh()](#AbstractGlobe+refresh)
        * *[.setBaseImagery()](#AbstractGlobe+setBaseImagery)*
        * *[.getBaseElevation()](#AbstractGlobe+getBaseElevation)*
        * [.addLayer()](#AbstractGlobe+addLayer)
        * [.removeLayer()](#AbstractGlobe+removeLayer)
        * [.addAnimation()](#AbstractGlobe+addAnimation)
        * [.removeAnimation()](#AbstractGlobe+removeAnimation)
        * *[.getElevation()](#AbstractGlobe+getElevation)*
        * [.getViewportGeoBound()](#AbstractGlobe+getViewportGeoBound)
        * [.getLonLatFromPixel()](#AbstractGlobe+getLonLatFromPixel)
        * [.getPixelFromLonLat()](#AbstractGlobe+getPixelFromLonLat)
        * *[.render()](#AbstractGlobe+render)*
        * [.setCoordinateSystem()](#AbstractGlobe+setCoordinateSystem)
        * [.getCoordinateSystem()](#AbstractGlobe+getCoordinateSystem)
        * [.getRenderStats()](#AbstractGlobe+getRenderStats)
        * [.getRenderContext()](#AbstractGlobe+getRenderContext)
        * [.setRenderContext()](#AbstractGlobe+setRenderContext)
        * [.getTileManager()](#AbstractGlobe+getTileManager)
        * [.isEnabled()](#AbstractGlobe+isEnabled)

<a name="module_Globe.GlobeFactory"></a>

### Globe.GlobeFactory
Factory to create a globe.

**Kind**: static class of [<code>Globe</code>](#module_Globe)  
<a name="module_Globe.GlobeFactory.create"></a>

#### GlobeFactory.create(type, options) ⇒ [<code>Globe</code>](#Globe)
Creates a specific globe based on its type (e.g sky, planet).

**Kind**: static method of [<code>GlobeFactory</code>](#module_Globe.GlobeFactory)  
**Returns**: [<code>Globe</code>](#Globe) - a globe  
**Throws**:

- <code>RangeError</code> Will throw an error when the type is not part of [GLOBE](#GLOBE)

**See**

- [Planet](#module_Globe.Planet)
- [Sky](#module_Globe.Sky)


| Param | Type | Description |
| --- | --- | --- |
| type | [<code>GLOBE</code>](#GLOBE) | the type of globe |
| options | [<code>configuration</code>](#AbstractGlobe.configuration) | options to configure a globe |

<a name="module_Globe.Planet"></a>

### Globe.Planet ⇐ [<code>AbstractGlobe</code>](#AbstractGlobe)
Create a virtual planet in a HTML canvas element with its own coordinate reference system.

**Kind**: static class of [<code>Globe</code>](#module_Globe)  
**Extends**: [<code>AbstractGlobe</code>](#AbstractGlobe)  

* [.Planet](#module_Globe.Planet) ⇐ [<code>AbstractGlobe</code>](#AbstractGlobe)
    * [new Planet(options)](#new_module_Globe.Planet_new)
    * [.getType()](#AbstractGlobe+getType)
    * [.isSky()](#AbstractGlobe+isSky)
    * [.dispose()](#AbstractGlobe+dispose)
    * [.destroy()](#AbstractGlobe+destroy)
    * [.refresh()](#AbstractGlobe+refresh)
    * *[.setBaseImagery()](#AbstractGlobe+setBaseImagery)*
    * *[.getBaseElevation()](#AbstractGlobe+getBaseElevation)*
    * [.addLayer()](#AbstractGlobe+addLayer)
    * [.removeLayer()](#AbstractGlobe+removeLayer)
    * [.addAnimation()](#AbstractGlobe+addAnimation)
    * [.removeAnimation()](#AbstractGlobe+removeAnimation)
    * *[.getElevation()](#AbstractGlobe+getElevation)*
    * [.getViewportGeoBound()](#AbstractGlobe+getViewportGeoBound)
    * [.getLonLatFromPixel()](#AbstractGlobe+getLonLatFromPixel)
    * [.getPixelFromLonLat()](#AbstractGlobe+getPixelFromLonLat)
    * *[.render()](#AbstractGlobe+render)*
    * [.setCoordinateSystem()](#AbstractGlobe+setCoordinateSystem)
    * [.getCoordinateSystem()](#AbstractGlobe+getCoordinateSystem)
    * [.getRenderStats()](#AbstractGlobe+getRenderStats)
    * [.getRenderContext()](#AbstractGlobe+getRenderContext)
    * [.setRenderContext()](#AbstractGlobe+setRenderContext)
    * [.getTileManager()](#AbstractGlobe+getTileManager)
    * [.isEnabled()](#AbstractGlobe+isEnabled)

<a name="new_module_Globe.Planet_new"></a>

#### new Planet(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>configuration</code>](#AbstractGlobe.configuration) | Planet configuration |

<a name="AbstractGlobe+getType"></a>

#### planet.getType()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>getType</code>](#Globe+getType)  
<a name="AbstractGlobe+isSky"></a>

#### planet.isSky()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>isSky</code>](#Globe+isSky)  
<a name="AbstractGlobe+dispose"></a>

#### planet.dispose()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>dispose</code>](#Globe+dispose)  
<a name="AbstractGlobe+destroy"></a>

#### planet.destroy()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>destroy</code>](#Globe+destroy)  
<a name="AbstractGlobe+refresh"></a>

#### planet.refresh()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>refresh</code>](#Globe+refresh)  
<a name="AbstractGlobe+setBaseImagery"></a>

#### *planet.setBaseImagery()*
**Kind**: instance abstract method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>setBaseImagery</code>](#Globe+setBaseImagery)  
<a name="AbstractGlobe+getBaseElevation"></a>

#### *planet.getBaseElevation()*
**Kind**: instance abstract method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>getBaseElevation</code>](#Globe+getBaseElevation)  
<a name="AbstractGlobe+addLayer"></a>

#### planet.addLayer()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>addLayer</code>](#Globe+addLayer)  
<a name="AbstractGlobe+removeLayer"></a>

#### planet.removeLayer()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>removeLayer</code>](#Globe+removeLayer)  
<a name="AbstractGlobe+addAnimation"></a>

#### planet.addAnimation()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>addAnimation</code>](#Globe+addAnimation)  
<a name="AbstractGlobe+removeAnimation"></a>

#### planet.removeAnimation()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>removeAnimation</code>](#Globe+removeAnimation)  
<a name="AbstractGlobe+getElevation"></a>

#### *planet.getElevation()*
**Kind**: instance abstract method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>getElevation</code>](#Globe+getElevation)  
<a name="AbstractGlobe+getViewportGeoBound"></a>

#### planet.getViewportGeoBound()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>getViewportGeoBound</code>](#Globe+getViewportGeoBound)  
<a name="AbstractGlobe+getLonLatFromPixel"></a>

#### planet.getLonLatFromPixel()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>getLonLatFromPixel</code>](#Globe+getLonLatFromPixel)  
<a name="AbstractGlobe+getPixelFromLonLat"></a>

#### planet.getPixelFromLonLat()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>getPixelFromLonLat</code>](#Globe+getPixelFromLonLat)  
<a name="AbstractGlobe+render"></a>

#### *planet.render()*
**Kind**: instance abstract method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: <code>Globe#render</code>  
**Overrides**: [<code>render</code>](#AbstractGlobe+render)  
**Access**: protected  
<a name="AbstractGlobe+setCoordinateSystem"></a>

#### planet.setCoordinateSystem()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>setCoordinateSystem</code>](#Globe+setCoordinateSystem)  
<a name="AbstractGlobe+getCoordinateSystem"></a>

#### planet.getCoordinateSystem()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>getCoordinateSystem</code>](#Globe+getCoordinateSystem)  
<a name="AbstractGlobe+getRenderStats"></a>

#### planet.getRenderStats()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>getRenderStats</code>](#Globe+getRenderStats)  
<a name="AbstractGlobe+getRenderContext"></a>

#### planet.getRenderContext()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>getRenderContext</code>](#Globe+getRenderContext)  
<a name="AbstractGlobe+setRenderContext"></a>

#### planet.setRenderContext()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>setRenderContext</code>](#Globe+setRenderContext)  
<a name="AbstractGlobe+getTileManager"></a>

#### planet.getTileManager()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>getTileManager</code>](#Globe+getTileManager)  
<a name="AbstractGlobe+isEnabled"></a>

#### planet.isEnabled()
**Kind**: instance method of [<code>Planet</code>](#module_Globe.Planet)  
**Implements**: [<code>isEnabled</code>](#Globe+isEnabled)  
<a name="module_Globe.Sky"></a>

### Globe.Sky ⇐ [<code>AbstractGlobe</code>](#AbstractGlobe)
Create a virtual sky in a HTML canvas element with its own coordinate reference system.

The sky handles two different grids in the same time in order to display both
the galactic and equatorial rasters.

**Kind**: static class of [<code>Globe</code>](#module_Globe)  
**Extends**: [<code>AbstractGlobe</code>](#AbstractGlobe)  

* [.Sky](#module_Globe.Sky) ⇐ [<code>AbstractGlobe</code>](#AbstractGlobe)
    * [new Sky(options)](#new_module_Globe.Sky_new)
    * [.getType()](#AbstractGlobe+getType)
    * [.isSky()](#AbstractGlobe+isSky)
    * [.dispose()](#AbstractGlobe+dispose)
    * [.destroy()](#AbstractGlobe+destroy)
    * [.refresh()](#AbstractGlobe+refresh)
    * *[.setBaseImagery()](#AbstractGlobe+setBaseImagery)*
    * *[.getBaseElevation()](#AbstractGlobe+getBaseElevation)*
    * [.addLayer()](#AbstractGlobe+addLayer)
    * [.removeLayer()](#AbstractGlobe+removeLayer)
    * [.addAnimation()](#AbstractGlobe+addAnimation)
    * [.removeAnimation()](#AbstractGlobe+removeAnimation)
    * *[.getElevation()](#AbstractGlobe+getElevation)*
    * [.getViewportGeoBound()](#AbstractGlobe+getViewportGeoBound)
    * [.getLonLatFromPixel()](#AbstractGlobe+getLonLatFromPixel)
    * [.getPixelFromLonLat()](#AbstractGlobe+getPixelFromLonLat)
    * *[.render()](#AbstractGlobe+render)*
    * [.setCoordinateSystem()](#AbstractGlobe+setCoordinateSystem)
    * [.getCoordinateSystem()](#AbstractGlobe+getCoordinateSystem)
    * [.getRenderStats()](#AbstractGlobe+getRenderStats)
    * [.getRenderContext()](#AbstractGlobe+getRenderContext)
    * [.setRenderContext()](#AbstractGlobe+setRenderContext)
    * [.getTileManager()](#AbstractGlobe+getTileManager)
    * [.isEnabled()](#AbstractGlobe+isEnabled)

<a name="new_module_Globe.Sky_new"></a>

#### new Sky(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>configuration</code>](#AbstractGlobe.configuration) | Sky configuration |

<a name="AbstractGlobe+getType"></a>

#### sky.getType()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>getType</code>](#Globe+getType)  
<a name="AbstractGlobe+isSky"></a>

#### sky.isSky()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>isSky</code>](#Globe+isSky)  
<a name="AbstractGlobe+dispose"></a>

#### sky.dispose()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>dispose</code>](#Globe+dispose)  
<a name="AbstractGlobe+destroy"></a>

#### sky.destroy()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>destroy</code>](#Globe+destroy)  
<a name="AbstractGlobe+refresh"></a>

#### sky.refresh()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>refresh</code>](#Globe+refresh)  
<a name="AbstractGlobe+setBaseImagery"></a>

#### *sky.setBaseImagery()*
**Kind**: instance abstract method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>setBaseImagery</code>](#Globe+setBaseImagery)  
<a name="AbstractGlobe+getBaseElevation"></a>

#### *sky.getBaseElevation()*
**Kind**: instance abstract method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>getBaseElevation</code>](#Globe+getBaseElevation)  
<a name="AbstractGlobe+addLayer"></a>

#### sky.addLayer()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>addLayer</code>](#Globe+addLayer)  
<a name="AbstractGlobe+removeLayer"></a>

#### sky.removeLayer()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>removeLayer</code>](#Globe+removeLayer)  
<a name="AbstractGlobe+addAnimation"></a>

#### sky.addAnimation()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>addAnimation</code>](#Globe+addAnimation)  
<a name="AbstractGlobe+removeAnimation"></a>

#### sky.removeAnimation()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>removeAnimation</code>](#Globe+removeAnimation)  
<a name="AbstractGlobe+getElevation"></a>

#### *sky.getElevation()*
**Kind**: instance abstract method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>getElevation</code>](#Globe+getElevation)  
<a name="AbstractGlobe+getViewportGeoBound"></a>

#### sky.getViewportGeoBound()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>getViewportGeoBound</code>](#Globe+getViewportGeoBound)  
<a name="AbstractGlobe+getLonLatFromPixel"></a>

#### sky.getLonLatFromPixel()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>getLonLatFromPixel</code>](#Globe+getLonLatFromPixel)  
<a name="AbstractGlobe+getPixelFromLonLat"></a>

#### sky.getPixelFromLonLat()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>getPixelFromLonLat</code>](#Globe+getPixelFromLonLat)  
<a name="AbstractGlobe+render"></a>

#### *sky.render()*
**Kind**: instance abstract method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: <code>Globe#render</code>  
**Overrides**: [<code>render</code>](#AbstractGlobe+render)  
**Access**: protected  
<a name="AbstractGlobe+setCoordinateSystem"></a>

#### sky.setCoordinateSystem()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>setCoordinateSystem</code>](#Globe+setCoordinateSystem)  
<a name="AbstractGlobe+getCoordinateSystem"></a>

#### sky.getCoordinateSystem()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>getCoordinateSystem</code>](#Globe+getCoordinateSystem)  
<a name="AbstractGlobe+getRenderStats"></a>

#### sky.getRenderStats()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>getRenderStats</code>](#Globe+getRenderStats)  
<a name="AbstractGlobe+getRenderContext"></a>

#### sky.getRenderContext()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>getRenderContext</code>](#Globe+getRenderContext)  
<a name="AbstractGlobe+setRenderContext"></a>

#### sky.setRenderContext()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>setRenderContext</code>](#Globe+setRenderContext)  
<a name="AbstractGlobe+getTileManager"></a>

#### sky.getTileManager()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>getTileManager</code>](#Globe+getTileManager)  
<a name="AbstractGlobe+isEnabled"></a>

#### sky.isEnabled()
**Kind**: instance method of [<code>Sky</code>](#module_Globe.Sky)  
**Implements**: [<code>isEnabled</code>](#Globe+isEnabled)  
<a name="module_Layer"></a>

## Layer
A layer is an information that can be superimposed on another information.
<img src="../doc/images/gis_layers.gif">
It exists different natures of layer,
which are listed as below :
<ul>
    <li>[AtmosphereLayer](#module_Layer.AtmosphereLayer) : A layer to create an atmosphere on a planet.</li>
    <li>[BingLayer](#module_Layer.BingLayer): The Microsoft service proving a WMTS server.</li>
    <li>[CoordinateGridLayer](#module_Layer.CoordinateGridLayer) : A layer to create a grid on the sky</li>
    <li>[GeoJSONLayer](#module_Layer.GeoJsonLayer) : A layer to add a GeoJSON on the globe</li>
    <li>[GroundOverlayLayer](#module_Layer.GroundOverlayLayer) : A layer to draw an image overlay draped onto the terrain</li>
    <li>[HipsCatLayer](#module_Layer.HipsCatLayer) : A layer to draw a HIPS catalogue</li>
    <li>[HipsFitsLayer](#module_Layer.HipsFitsLayer) : A layer to draw an Hips Fits</li>
    <li>[HipsGraphicLayer](#module_Layer.HipsGraphicLayer) : A layer to draw a Hips JPEG/PNG</li>
    <li>[MocLayer](#module_Layer.MocLayer) : A layer to draw a multi-order-coverage index</li>
    <li>[OpenSearchLayer](#module_Layer.OpenSearchLayer) : A layer to draw the result from an open search service</li>
    <li>[OSMLayer](#module_Layer.OSMLayer) : A layer to display data coming from OpenStreetMap server</li>
    <li>[PlanetLayer](#module_Layer.PlanetLayer) : A layer to save all layers of a planet</li>
    <li>[TileWireframeLayer](#module_Layer.TileWireframeLayer) : A layer to draw a grid on the planet</li>
    <li>[VectorLayer](#module_Layer.VectorLayer) : A layer to draw a vector</li>
    <li>[WCSElevationLayer](#module_Layer.WCSElevationLayer) : A layer to draw the elevation</li>
    <li>[WMSElevationLayer](#module_Layer.WMSElevationLayer) : A layer to draw the elevation</li>
    <li>[WMSLayer](#module_Layer.WMSLayer) : A layer to draw images coming from the WMS server</li>
    <li>[WMTSLayer](#module_Layer.WMTSLayer) : A layer to draw predefined tiles coming from a WMTS server</li>
</ul>
<br/>
In addition to the classes, a [factory](#module_Layer.LayerFactory) is available to help for creating layer.
Once the layer is created, the client can handle it by the use of its [interface](#Layer).

**Implements**: [<code>Layer</code>](#Layer)  

* [Layer](#module_Layer)
    * [.AtmosphereLayer](#module_Layer.AtmosphereLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
        * [new AtmosphereLayer(options)](#new_module_Layer.AtmosphereLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._attach()](#AbstractLayer+_attach)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.BingLayer](#module_Layer.BingLayer) ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
        * [new BingLayer(options)](#new_module_Layer.BingLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.CoordinateGridLayer](#module_Layer.CoordinateGridLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
        * [new CoordinateGridLayer(options)](#new_module_Layer.CoordinateGridLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._attach()](#AbstractLayer+_attach)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.GeoJsonLayer](#module_Layer.GeoJsonLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
        * [new GeoJsonLayer(options)](#new_module_Layer.GeoJsonLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._attach()](#AbstractLayer+_attach)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.GroundOverlayLayer](#module_Layer.GroundOverlayLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
        * [new GroundOverlayLayer(options)](#new_module_Layer.GroundOverlayLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._attach()](#AbstractLayer+_attach)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.HipsCatLayer](#module_Layer.HipsCatLayer)
        * [new HipsCatLayer(options)](#new_module_Layer.HipsCatLayer_new)
        * [.launchRequest(tile, url)](#module_Layer.HipsCatLayer+launchRequest)
        * [.addFeature(feature, tile)](#module_Layer.HipsCatLayer+addFeature)
        * [.removeFeature(identifier, tile)](#module_Layer.HipsCatLayer+removeFeature)
        * [.modifyFeatureStyle(feature, style)](#module_Layer.HipsCatLayer+modifyFeatureStyle)
        * [.generate(tile)](#module_Layer.HipsCatLayer+generate)
        * [.buildUrl(tile)](#module_Layer.HipsCatLayer+buildUrl) ⇒ <code>\*</code>
        * [.getUrl(tile)](#module_Layer.HipsCatLayer+getUrl) ⇒ <code>\*</code>
        * [.render(tiles)](#module_Layer.HipsCatLayer+render)
    * [.HipsFitsLayer](#module_Layer.HipsFitsLayer) ⇐ [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)
        * [new HipsFitsLayer(hipsMetadata, options)](#new_module_Layer.HipsFitsLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.HipsGraphicLayer](#module_Layer.HipsGraphicLayer) ⇐ [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)
        * [new HipsGraphicLayer(hipsMetadata, options)](#new_module_Layer.HipsGraphicLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.LayerFactory](#module_Layer.LayerFactory)
        * [.create(options)](#module_Layer.LayerFactory.create) ⇒ [<code>AbstractLayer</code>](#AbstractLayer)
    * [.MocLayer](#module_Layer.MocLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
        * [new MocLayer(options)](#new_module_Layer.MocLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._attach()](#AbstractLayer+_attach)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.OSMLayer](#module_Layer.OSMLayer) ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
        * [new OSMLayer(options)](#new_module_Layer.OSMLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.OpenSearchLayer](#module_Layer.OpenSearchLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
        * [new OpenSearchLayer(options)](#new_module_Layer.OpenSearchLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._attach()](#AbstractLayer+_attach)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.PlanetLayer](#module_Layer.PlanetLayer)
        * [new PlanetLayer(options)](#new_module_Layer.PlanetLayer_new)
    * [.TileWireframeLayer](#module_Layer.TileWireframeLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
        * [new TileWireframeLayer(options)](#new_module_Layer.TileWireframeLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._attach()](#AbstractLayer+_attach)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.VectorLayer](#module_Layer.VectorLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
        * [new VectorLayer(options)](#new_module_Layer.VectorLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._attach()](#AbstractLayer+_attach)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.WCSElevationLayer](#module_Layer.WCSElevationLayer) ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
        * [new WCSElevationLayer(options)](#new_module_Layer.WCSElevationLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.WMSElevationLayer](#module_Layer.WMSElevationLayer) ⇐ <code>WMSLayer</code>
        * [new WMSElevationLayer(options)](#new_module_Layer.WMSElevationLayer_new)
        * [.getUrl(tile)](#WMSLayer+getUrl) ⇒ <code>String</code>
        * [.getBaseURl()](#WMSLayer+getBaseURl)
    * [.WMSLayer](#module_Layer.WMSLayer) ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
        * [new WMSLayer(options)](#new_module_Layer.WMSLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * [.WMTSLayer](#module_Layer.WMTSLayer) ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
        * [new WMTSLayer(options)](#new_module_Layer.WMTSLayer_new)
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="module_Layer.AtmosphereLayer"></a>

### Layer.AtmosphereLayer ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
Creates an atmosphere on the planet.

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractLayer</code>](#AbstractLayer)  

* [.AtmosphereLayer](#module_Layer.AtmosphereLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
    * [new AtmosphereLayer(options)](#new_module_Layer.AtmosphereLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._attach()](#AbstractLayer+_attach)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.AtmosphereLayer_new"></a>

#### new AtmosphereLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>atmosphere_configuration</code>](#AbstractLayer.atmosphere_configuration) | Atmosphere configuration. |

<a name="AbstractLayer+getGlobe"></a>

#### atmosphereLayer.getGlobe()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### atmosphereLayer.getID()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### atmosphereLayer.getName()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### atmosphereLayer.getAttribution()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### atmosphereLayer.getCopyrightUrl()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### atmosphereLayer.getAck()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### atmosphereLayer.getIcon()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### atmosphereLayer.getDescription()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### atmosphereLayer.isVisible()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### atmosphereLayer.setVisible()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### atmosphereLayer.getOpacity()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### atmosphereLayer.setOpacity()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### atmosphereLayer.getProperties()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### atmosphereLayer.getType()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### atmosphereLayer.isPickable()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### atmosphereLayer.isType()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### atmosphereLayer.getServices()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### atmosphereLayer.getCoordinateSystem()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_attach"></a>

#### atmosphereLayer._attach()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>_attach</code>](#Layer+_attach)  
<a name="AbstractLayer+_detach"></a>

#### atmosphereLayer._detach()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### atmosphereLayer.getBaseURl()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### atmosphereLayer.getDataType()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### atmosphereLayer.getFormat()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### atmosphereLayer.isDeletable()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### atmosphereLayer.getColor()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### atmosphereLayer.getStyle()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### atmosphereLayer.getAvailableServices()
**Kind**: instance method of [<code>AtmosphereLayer</code>](#module_Layer.AtmosphereLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.BingLayer"></a>

### Layer.BingLayer ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
Bing Maps is a web mapping service provided as a part of Microsoft's Bing suite of search engines and powered
by the Bing Maps for Enterprise framework.

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**See**: [https://en.wikipedia.org/wiki/Bing_Maps](https://en.wikipedia.org/wiki/Bing_Maps)  

* [.BingLayer](#module_Layer.BingLayer) ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
    * [new BingLayer(options)](#new_module_Layer.BingLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.BingLayer_new"></a>

#### new BingLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>bing_configuration</code>](#AbstractRasterLayer.bing_configuration) | Bing Layer configuration |

<a name="AbstractLayer+getGlobe"></a>

#### bingLayer.getGlobe()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### bingLayer.getID()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### bingLayer.getName()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### bingLayer.getAttribution()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### bingLayer.getCopyrightUrl()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### bingLayer.getAck()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### bingLayer.getIcon()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### bingLayer.getDescription()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### bingLayer.isVisible()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### bingLayer.setVisible()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### bingLayer.getOpacity()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### bingLayer.setOpacity()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### bingLayer.getProperties()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### bingLayer.getType()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### bingLayer.isPickable()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### bingLayer.isType()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### bingLayer.getServices()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### bingLayer.getCoordinateSystem()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_detach"></a>

#### bingLayer._detach()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### bingLayer.getBaseURl()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### bingLayer.getDataType()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### bingLayer.getFormat()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### bingLayer.isDeletable()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### bingLayer.getColor()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### bingLayer.getStyle()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### bingLayer.getAvailableServices()
**Kind**: instance method of [<code>BingLayer</code>](#module_Layer.BingLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.CoordinateGridLayer"></a>

### Layer.CoordinateGridLayer ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
A layer for coordinate grid

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractLayer</code>](#AbstractLayer)  

* [.CoordinateGridLayer](#module_Layer.CoordinateGridLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
    * [new CoordinateGridLayer(options)](#new_module_Layer.CoordinateGridLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._attach()](#AbstractLayer+_attach)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.CoordinateGridLayer_new"></a>

#### new CoordinateGridLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>coordinateGrid_configuration</code>](#AbstractLayer.coordinateGrid_configuration) | coordinate grid layer configuration |

<a name="AbstractLayer+getGlobe"></a>

#### coordinateGridLayer.getGlobe()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### coordinateGridLayer.getID()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### coordinateGridLayer.getName()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### coordinateGridLayer.getAttribution()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### coordinateGridLayer.getCopyrightUrl()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### coordinateGridLayer.getAck()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### coordinateGridLayer.getIcon()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### coordinateGridLayer.getDescription()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### coordinateGridLayer.isVisible()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### coordinateGridLayer.setVisible()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### coordinateGridLayer.getOpacity()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### coordinateGridLayer.setOpacity()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### coordinateGridLayer.getProperties()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### coordinateGridLayer.getType()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### coordinateGridLayer.isPickable()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### coordinateGridLayer.isType()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### coordinateGridLayer.getServices()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### coordinateGridLayer.getCoordinateSystem()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_attach"></a>

#### coordinateGridLayer._attach()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>_attach</code>](#Layer+_attach)  
<a name="AbstractLayer+_detach"></a>

#### coordinateGridLayer._detach()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### coordinateGridLayer.getBaseURl()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### coordinateGridLayer.getDataType()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### coordinateGridLayer.getFormat()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### coordinateGridLayer.isDeletable()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### coordinateGridLayer.getColor()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### coordinateGridLayer.getStyle()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### coordinateGridLayer.getAvailableServices()
**Kind**: instance method of [<code>CoordinateGridLayer</code>](#module_Layer.CoordinateGridLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.GeoJsonLayer"></a>

### Layer.GeoJsonLayer ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
Create a layer to display vector data in GeoJSON format.

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractLayer</code>](#AbstractLayer)  

* [.GeoJsonLayer](#module_Layer.GeoJsonLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
    * [new GeoJsonLayer(options)](#new_module_Layer.GeoJsonLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._attach()](#AbstractLayer+_attach)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.GeoJsonLayer_new"></a>

#### new GeoJsonLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>geojson_configuration</code>](#AbstractLayer.geojson_configuration) | GeoJsonLayer configuration |

<a name="AbstractLayer+getGlobe"></a>

#### geoJsonLayer.getGlobe()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### geoJsonLayer.getID()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### geoJsonLayer.getName()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### geoJsonLayer.getAttribution()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### geoJsonLayer.getCopyrightUrl()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### geoJsonLayer.getAck()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### geoJsonLayer.getIcon()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### geoJsonLayer.getDescription()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### geoJsonLayer.isVisible()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### geoJsonLayer.setVisible()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### geoJsonLayer.getOpacity()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### geoJsonLayer.setOpacity()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### geoJsonLayer.getProperties()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### geoJsonLayer.getType()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### geoJsonLayer.isPickable()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### geoJsonLayer.isType()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### geoJsonLayer.getServices()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### geoJsonLayer.getCoordinateSystem()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_attach"></a>

#### geoJsonLayer._attach()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>_attach</code>](#Layer+_attach)  
<a name="AbstractLayer+_detach"></a>

#### geoJsonLayer._detach()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### geoJsonLayer.getBaseURl()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### geoJsonLayer.getDataType()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### geoJsonLayer.getFormat()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### geoJsonLayer.isDeletable()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### geoJsonLayer.getColor()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### geoJsonLayer.getStyle()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### geoJsonLayer.getAvailableServices()
**Kind**: instance method of [<code>GeoJsonLayer</code>](#module_Layer.GeoJsonLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.GroundOverlayLayer"></a>

### Layer.GroundOverlayLayer ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
This layer draws an image overlay draped onto the terrain

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractLayer</code>](#AbstractLayer)  

* [.GroundOverlayLayer](#module_Layer.GroundOverlayLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
    * [new GroundOverlayLayer(options)](#new_module_Layer.GroundOverlayLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._attach()](#AbstractLayer+_attach)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.GroundOverlayLayer_new"></a>

#### new GroundOverlayLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>groundOverlay_configuration</code>](#AbstractLayer.groundOverlay_configuration) | Ground overlay configuration |

<a name="AbstractLayer+getGlobe"></a>

#### groundOverlayLayer.getGlobe()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### groundOverlayLayer.getID()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### groundOverlayLayer.getName()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### groundOverlayLayer.getAttribution()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### groundOverlayLayer.getCopyrightUrl()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### groundOverlayLayer.getAck()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### groundOverlayLayer.getIcon()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### groundOverlayLayer.getDescription()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### groundOverlayLayer.isVisible()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### groundOverlayLayer.setVisible()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### groundOverlayLayer.getOpacity()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### groundOverlayLayer.setOpacity()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### groundOverlayLayer.getProperties()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### groundOverlayLayer.getType()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### groundOverlayLayer.isPickable()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### groundOverlayLayer.isType()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### groundOverlayLayer.getServices()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### groundOverlayLayer.getCoordinateSystem()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_attach"></a>

#### groundOverlayLayer._attach()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>_attach</code>](#Layer+_attach)  
<a name="AbstractLayer+_detach"></a>

#### groundOverlayLayer._detach()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### groundOverlayLayer.getBaseURl()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### groundOverlayLayer.getDataType()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### groundOverlayLayer.getFormat()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### groundOverlayLayer.isDeletable()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### groundOverlayLayer.getColor()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### groundOverlayLayer.getStyle()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### groundOverlayLayer.getAvailableServices()
**Kind**: instance method of [<code>GroundOverlayLayer</code>](#module_Layer.GroundOverlayLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.HipsCatLayer"></a>

### Layer.HipsCatLayer
**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**See**: [Hips standard](http://www.ivoa.net/documents/HiPS/20170406/index.html)  

* [.HipsCatLayer](#module_Layer.HipsCatLayer)
    * [new HipsCatLayer(options)](#new_module_Layer.HipsCatLayer_new)
    * [.launchRequest(tile, url)](#module_Layer.HipsCatLayer+launchRequest)
    * [.addFeature(feature, tile)](#module_Layer.HipsCatLayer+addFeature)
    * [.removeFeature(identifier, tile)](#module_Layer.HipsCatLayer+removeFeature)
    * [.modifyFeatureStyle(feature, style)](#module_Layer.HipsCatLayer+modifyFeatureStyle)
    * [.generate(tile)](#module_Layer.HipsCatLayer+generate)
    * [.buildUrl(tile)](#module_Layer.HipsCatLayer+buildUrl) ⇒ <code>\*</code>
    * [.getUrl(tile)](#module_Layer.HipsCatLayer+getUrl) ⇒ <code>\*</code>
    * [.render(tiles)](#module_Layer.HipsCatLayer+render)

<a name="new_module_Layer.HipsCatLayer_new"></a>

#### new HipsCatLayer(options)
Create a HIPS catalogue


| Param | Type | Description |
| --- | --- | --- |
| options | [<code>hipsCat_configuration</code>](#AbstractLayer.hipsCat_configuration) | Hip catalogue configuration |

<a name="module_Layer.HipsCatLayer+launchRequest"></a>

#### hipsCatLayer.launchRequest(tile, url)
Launches request to the HipsCatLayer service

**Kind**: instance method of [<code>HipsCatLayer</code>](#module_Layer.HipsCatLayer)  
**Emits**: [<code>startLoad</code>](#Context+event_startLoad), [<code>endLoad</code>](#Context+event_endLoad), [<code>features:added</code>](#Context+features_added)  

| Param |
| --- |
| tile | 
| url | 

<a name="module_Layer.HipsCatLayer+addFeature"></a>

#### hipsCatLayer.addFeature(feature, tile)
Adds feature to the layer and to the tile extension

**Kind**: instance method of [<code>HipsCatLayer</code>](#module_Layer.HipsCatLayer)  

| Param |
| --- |
| feature | 
| tile | 

<a name="module_Layer.HipsCatLayer+removeFeature"></a>

#### hipsCatLayer.removeFeature(identifier, tile)
Removes feature from Dynamic HipsCatLayer layer

**Kind**: instance method of [<code>HipsCatLayer</code>](#module_Layer.HipsCatLayer)  

| Param |
| --- |
| identifier | 
| tile | 

<a name="module_Layer.HipsCatLayer+modifyFeatureStyle"></a>

#### hipsCatLayer.modifyFeatureStyle(feature, style)
Modifies feature style

**Kind**: instance method of [<code>HipsCatLayer</code>](#module_Layer.HipsCatLayer)  

| Param |
| --- |
| feature | 
| style | 

<a name="module_Layer.HipsCatLayer+generate"></a>

#### hipsCatLayer.generate(tile)
Generates the tile data

**Kind**: instance method of [<code>HipsCatLayer</code>](#module_Layer.HipsCatLayer)  

| Param |
| --- |
| tile | 

<a name="module_Layer.HipsCatLayer+buildUrl"></a>

#### hipsCatLayer.buildUrl(tile) ⇒ <code>\*</code>
Builds URL

**Kind**: instance method of [<code>HipsCatLayer</code>](#module_Layer.HipsCatLayer)  

| Param |
| --- |
| tile | 

<a name="module_Layer.HipsCatLayer+getUrl"></a>

#### hipsCatLayer.getUrl(tile) ⇒ <code>\*</code>
Get Tile URL.

**Kind**: instance method of [<code>HipsCatLayer</code>](#module_Layer.HipsCatLayer)  

| Param |
| --- |
| tile | 

<a name="module_Layer.HipsCatLayer+render"></a>

#### hipsCatLayer.render(tiles)
Render function

**Kind**: instance method of [<code>HipsCatLayer</code>](#module_Layer.HipsCatLayer)  

| Param | Description |
| --- | --- |
| tiles | The array of tiles to render |

<a name="module_Layer.HipsFitsLayer"></a>

### Layer.HipsFitsLayer ⇐ [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)
This layer draws an Hips Fits Image

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**See**: [Hips standard](http://www.ivoa.net/documents/HiPS/20170406/index.html)  

* [.HipsFitsLayer](#module_Layer.HipsFitsLayer) ⇐ [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)
    * [new HipsFitsLayer(hipsMetadata, options)](#new_module_Layer.HipsFitsLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.HipsFitsLayer_new"></a>

#### new HipsFitsLayer(hipsMetadata, options)

| Param | Type | Description |
| --- | --- | --- |
| hipsMetadata | <code>Object</code> | HIPS Metadata |
| options | [<code>hipsFits_configuration</code>](#AbstractHipsLayer.hipsFits_configuration) | HipsFits configuration |

<a name="AbstractLayer+getGlobe"></a>

#### hipsFitsLayer.getGlobe()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### hipsFitsLayer.getID()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### hipsFitsLayer.getName()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### hipsFitsLayer.getAttribution()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### hipsFitsLayer.getCopyrightUrl()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### hipsFitsLayer.getAck()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### hipsFitsLayer.getIcon()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### hipsFitsLayer.getDescription()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### hipsFitsLayer.isVisible()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### hipsFitsLayer.setVisible()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### hipsFitsLayer.getOpacity()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### hipsFitsLayer.setOpacity()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### hipsFitsLayer.getProperties()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### hipsFitsLayer.getType()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### hipsFitsLayer.isPickable()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### hipsFitsLayer.isType()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### hipsFitsLayer.getServices()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### hipsFitsLayer.getCoordinateSystem()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_detach"></a>

#### hipsFitsLayer._detach()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### hipsFitsLayer.getBaseURl()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### hipsFitsLayer.getDataType()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### hipsFitsLayer.getFormat()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### hipsFitsLayer.isDeletable()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### hipsFitsLayer.getColor()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### hipsFitsLayer.getStyle()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### hipsFitsLayer.getAvailableServices()
**Kind**: instance method of [<code>HipsFitsLayer</code>](#module_Layer.HipsFitsLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.HipsGraphicLayer"></a>

### Layer.HipsGraphicLayer ⇐ [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)
This layer draws an Hips Image

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Emits**: [<code>baseLayersError</code>](#Context+event_baseLayersError)  
**See**: [Hips standard](http://www.ivoa.net/documents/HiPS/20170406/index.html)  

* [.HipsGraphicLayer](#module_Layer.HipsGraphicLayer) ⇐ [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)
    * [new HipsGraphicLayer(hipsMetadata, options)](#new_module_Layer.HipsGraphicLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.HipsGraphicLayer_new"></a>

#### new HipsGraphicLayer(hipsMetadata, options)

| Param | Type | Description |
| --- | --- | --- |
| hipsMetadata | [<code>HipsMetadata</code>](#HipsMetadata) |  |
| options | [<code>graphic_configuration</code>](#AbstractHipsLayer.graphic_configuration) | HipsGraphic configuration |

<a name="AbstractLayer+getGlobe"></a>

#### hipsGraphicLayer.getGlobe()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### hipsGraphicLayer.getID()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### hipsGraphicLayer.getName()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### hipsGraphicLayer.getAttribution()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### hipsGraphicLayer.getCopyrightUrl()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### hipsGraphicLayer.getAck()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### hipsGraphicLayer.getIcon()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### hipsGraphicLayer.getDescription()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### hipsGraphicLayer.isVisible()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### hipsGraphicLayer.setVisible()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### hipsGraphicLayer.getOpacity()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### hipsGraphicLayer.setOpacity()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### hipsGraphicLayer.getProperties()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### hipsGraphicLayer.getType()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### hipsGraphicLayer.isPickable()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### hipsGraphicLayer.isType()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### hipsGraphicLayer.getServices()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### hipsGraphicLayer.getCoordinateSystem()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_detach"></a>

#### hipsGraphicLayer._detach()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### hipsGraphicLayer.getBaseURl()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### hipsGraphicLayer.getDataType()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### hipsGraphicLayer.getFormat()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### hipsGraphicLayer.isDeletable()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### hipsGraphicLayer.getColor()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### hipsGraphicLayer.getStyle()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### hipsGraphicLayer.getAvailableServices()
**Kind**: instance method of [<code>HipsGraphicLayer</code>](#module_Layer.HipsGraphicLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.LayerFactory"></a>

### Layer.LayerFactory
Factory to create a layer

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
<a name="module_Layer.LayerFactory.create"></a>

#### LayerFactory.create(options) ⇒ [<code>AbstractLayer</code>](#AbstractLayer)
Factory for Layer.

**Kind**: static method of [<code>LayerFactory</code>](#module_Layer.LayerFactory)  
**Returns**: [<code>AbstractLayer</code>](#AbstractLayer) - - Object to handle Layer  
**Throw**: "Unable to create the layer"  
**See**

- [AtmosphereLayer](#module_Layer.AtmosphereLayer) : A layer to create an atmosphere on a planet.
- [BingLayer](#module_Layer.BingLayer): The Microsoft service proving a WMTS server.
- [CoordinateGridLayer](#module_Layer.CoordinateGridLayer) : A layer to create a grid on the sky
- [GeoJSONLayer](#module_Layer.GeoJsonLayer) : A layer to add a GeoJSON on the globe
- [GroundOverlayLayer](#module_Layer.GroundOverlayLayer) : A layer to draw an image overlay draped onto the terrain
- [HipsCatLayer](#module_Layer.HipsCatLayer) : A layer to draw a HIPS catalogue
- [HipsFitsLayer](#module_Layer.HipsFitsLayer) : A layer to draw an Hips Fits
- [HipsGraphicLayer](#module_Layer.HipsGraphicLayer) : A layer to draw a Hips JPEG/PNG
- [MocLayer](#module_Layer.MocLayer) : A layer to draw a multi-order-coverage index
- [OpenSearchLayer](#module_Layer.OpenSearchLayer) : A layer to draw the result from an open search service
- [OSMLayer](#module_Layer.OSMLayer) : A layer to display data coming from OpenStreetMap server
- [PlanetLayer](#module_Layer.PlanetLayer) : A layer to save all layers of a planet
- [TileWireframeLayer](#module_Layer.TileWireframeLayer) : A layer to draw a grid on the planet
- [VectorLayer](#module_Layer.VectorLayer) : A layer to draw a vector
- [WCSElevationLayer](#module_Layer.WCSElevationLayer) : A layer to draw the elevation
- [WMSElevationLayer](#module_Layer.WMSElevationLayer) : A layer to draw the elevation
- [WMSLayer](#module_Layer.WMSLayer) : A layer to draw images coming from the WMS server
- [WMTSLayer](#module_Layer.WMTSLayer) : A layer to draw predefined tiles coming from a WMTS server


| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | See the base properties [configuration](#AbstractLayer.configuration) and specific properties for specific layers |
| options.type | <code>string</code> | one of the following value {Constants.Layer} |

<a name="module_Layer.MocLayer"></a>

### Layer.MocLayer ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
This layer draws a MOC data

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractLayer</code>](#AbstractLayer)  
**See**: [Moc](http://www.ivoa.net/documents/MOC/20140602/index.html)  

* [.MocLayer](#module_Layer.MocLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
    * [new MocLayer(options)](#new_module_Layer.MocLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._attach()](#AbstractLayer+_attach)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.MocLayer_new"></a>

#### new MocLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>moc_configuration</code>](#AbstractLayer.moc_configuration) | Moc layer configuration |

<a name="AbstractLayer+getGlobe"></a>

#### mocLayer.getGlobe()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### mocLayer.getID()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### mocLayer.getName()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### mocLayer.getAttribution()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### mocLayer.getCopyrightUrl()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### mocLayer.getAck()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### mocLayer.getIcon()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### mocLayer.getDescription()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### mocLayer.isVisible()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### mocLayer.setVisible()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### mocLayer.getOpacity()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### mocLayer.setOpacity()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### mocLayer.getProperties()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### mocLayer.getType()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### mocLayer.isPickable()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### mocLayer.isType()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### mocLayer.getServices()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### mocLayer.getCoordinateSystem()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_attach"></a>

#### mocLayer._attach()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>_attach</code>](#Layer+_attach)  
<a name="AbstractLayer+_detach"></a>

#### mocLayer._detach()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### mocLayer.getBaseURl()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### mocLayer.getDataType()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### mocLayer.getFormat()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### mocLayer.isDeletable()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### mocLayer.getColor()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### mocLayer.getStyle()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### mocLayer.getAvailableServices()
**Kind**: instance method of [<code>MocLayer</code>](#module_Layer.MocLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.OSMLayer"></a>

### Layer.OSMLayer ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
A layer to display data coming from OpenStreetMap server. OpenStreetMap (OSM) is a collaborative project to
create a free editable map of the world

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  

* [.OSMLayer](#module_Layer.OSMLayer) ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
    * [new OSMLayer(options)](#new_module_Layer.OSMLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.OSMLayer_new"></a>

#### new OSMLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>osm_configuration</code>](#AbstractRasterLayer.osm_configuration) | OSM Configuration |

<a name="AbstractLayer+getGlobe"></a>

#### osmLayer.getGlobe()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### osmLayer.getID()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### osmLayer.getName()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### osmLayer.getAttribution()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### osmLayer.getCopyrightUrl()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### osmLayer.getAck()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### osmLayer.getIcon()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### osmLayer.getDescription()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### osmLayer.isVisible()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### osmLayer.setVisible()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### osmLayer.getOpacity()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### osmLayer.setOpacity()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### osmLayer.getProperties()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### osmLayer.getType()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### osmLayer.isPickable()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### osmLayer.isType()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### osmLayer.getServices()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### osmLayer.getCoordinateSystem()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_detach"></a>

#### osmLayer._detach()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### osmLayer.getBaseURl()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### osmLayer.getDataType()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### osmLayer.getFormat()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### osmLayer.isDeletable()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### osmLayer.getColor()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### osmLayer.getStyle()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### osmLayer.getAvailableServices()
**Kind**: instance method of [<code>OSMLayer</code>](#module_Layer.OSMLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.OpenSearchLayer"></a>

### Layer.OpenSearchLayer ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
This layer draws an OpenSearch dynamic layer

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractLayer</code>](#AbstractLayer)  

* [.OpenSearchLayer](#module_Layer.OpenSearchLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
    * [new OpenSearchLayer(options)](#new_module_Layer.OpenSearchLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._attach()](#AbstractLayer+_attach)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.OpenSearchLayer_new"></a>

#### new OpenSearchLayer(options)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| options | <code>Object</code> |  | Configuration properties for the layer. See [AbstractLayer](#AbstractLayer) for base properties |
| options.serviceUrl | <code>String</code> |  | Url of OpenSearch description XML file |
| [options.minOrder] | <code>int</code> | <code>5</code> | Starting order for OpenSearch requests |
| [options.maxRequests] | <code>int</code> | <code>2</code> | Max request |
| [options.invertY] | <code>Boolean</code> | <code>false</code> | a boolean, if set all the image data of current layer is flipped along the vertical axis |
| [options.coordSystemRequired] | <code>Boolean</code> | <code>true</code> |  |
| [options.style] | [<code>FeatureStyle</code>](#FeatureStyle) | <code>new FeatureStyle()</code> |  |

<a name="AbstractLayer+getGlobe"></a>

#### openSearchLayer.getGlobe()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### openSearchLayer.getID()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### openSearchLayer.getName()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### openSearchLayer.getAttribution()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### openSearchLayer.getCopyrightUrl()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### openSearchLayer.getAck()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### openSearchLayer.getIcon()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### openSearchLayer.getDescription()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### openSearchLayer.isVisible()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### openSearchLayer.setVisible()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### openSearchLayer.getOpacity()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### openSearchLayer.setOpacity()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### openSearchLayer.getProperties()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### openSearchLayer.getType()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### openSearchLayer.isPickable()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### openSearchLayer.isType()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### openSearchLayer.getServices()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### openSearchLayer.getCoordinateSystem()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_attach"></a>

#### openSearchLayer._attach()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>_attach</code>](#Layer+_attach)  
<a name="AbstractLayer+_detach"></a>

#### openSearchLayer._detach()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### openSearchLayer.getBaseURl()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### openSearchLayer.getDataType()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### openSearchLayer.getFormat()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### openSearchLayer.isDeletable()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### openSearchLayer.getColor()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### openSearchLayer.getStyle()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### openSearchLayer.getAvailableServices()
**Kind**: instance method of [<code>OpenSearchLayer</code>](#module_Layer.OpenSearchLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.PlanetLayer"></a>

### Layer.PlanetLayer
**Kind**: static class of [<code>Layer</code>](#module_Layer)  
<a name="new_module_Layer.PlanetLayer_new"></a>

#### new PlanetLayer(options)
Planet layer.


| Param | Type | Description |
| --- | --- | --- |
| options | [<code>AbstractLayer</code>](#AbstractLayer) | See  for base properties |
| options.elevation | <code>Object</code> |  |

<a name="module_Layer.TileWireframeLayer"></a>

### Layer.TileWireframeLayer ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
This layer draws an TileWireframe  layer

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractLayer</code>](#AbstractLayer)  

* [.TileWireframeLayer](#module_Layer.TileWireframeLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
    * [new TileWireframeLayer(options)](#new_module_Layer.TileWireframeLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._attach()](#AbstractLayer+_attach)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.TileWireframeLayer_new"></a>

#### new TileWireframeLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>tileWireFrame_configuration</code>](#AbstractLayer.tileWireFrame_configuration) | TileWireFrame configuration |

<a name="AbstractLayer+getGlobe"></a>

#### tileWireframeLayer.getGlobe()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### tileWireframeLayer.getID()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### tileWireframeLayer.getName()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### tileWireframeLayer.getAttribution()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### tileWireframeLayer.getCopyrightUrl()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### tileWireframeLayer.getAck()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### tileWireframeLayer.getIcon()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### tileWireframeLayer.getDescription()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### tileWireframeLayer.isVisible()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### tileWireframeLayer.setVisible()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### tileWireframeLayer.getOpacity()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### tileWireframeLayer.setOpacity()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### tileWireframeLayer.getProperties()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### tileWireframeLayer.getType()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### tileWireframeLayer.isPickable()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### tileWireframeLayer.isType()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### tileWireframeLayer.getServices()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### tileWireframeLayer.getCoordinateSystem()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_attach"></a>

#### tileWireframeLayer._attach()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>_attach</code>](#Layer+_attach)  
<a name="AbstractLayer+_detach"></a>

#### tileWireframeLayer._detach()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### tileWireframeLayer.getBaseURl()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### tileWireframeLayer.getDataType()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### tileWireframeLayer.getFormat()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### tileWireframeLayer.isDeletable()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### tileWireframeLayer.getColor()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### tileWireframeLayer.getStyle()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### tileWireframeLayer.getAvailableServices()
**Kind**: instance method of [<code>TileWireframeLayer</code>](#module_Layer.TileWireframeLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.VectorLayer"></a>

### Layer.VectorLayer ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
Create a layer to display vector data in GeoJSON format.

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractLayer</code>](#AbstractLayer)  

* [.VectorLayer](#module_Layer.VectorLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
    * [new VectorLayer(options)](#new_module_Layer.VectorLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._attach()](#AbstractLayer+_attach)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.VectorLayer_new"></a>

#### new VectorLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>vector_configuration</code>](#AbstractLayer.vector_configuration) | Vector configuration |

<a name="AbstractLayer+getGlobe"></a>

#### vectorLayer.getGlobe()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### vectorLayer.getID()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### vectorLayer.getName()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### vectorLayer.getAttribution()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### vectorLayer.getCopyrightUrl()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### vectorLayer.getAck()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### vectorLayer.getIcon()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### vectorLayer.getDescription()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### vectorLayer.isVisible()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### vectorLayer.setVisible()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### vectorLayer.getOpacity()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### vectorLayer.setOpacity()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### vectorLayer.getProperties()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### vectorLayer.getType()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### vectorLayer.isPickable()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### vectorLayer.isType()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### vectorLayer.getServices()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### vectorLayer.getCoordinateSystem()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_attach"></a>

#### vectorLayer._attach()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>_attach</code>](#Layer+_attach)  
<a name="AbstractLayer+_detach"></a>

#### vectorLayer._detach()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### vectorLayer.getBaseURl()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### vectorLayer.getDataType()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### vectorLayer.getFormat()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### vectorLayer.isDeletable()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### vectorLayer.getColor()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### vectorLayer.getStyle()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### vectorLayer.getAvailableServices()
**Kind**: instance method of [<code>VectorLayer</code>](#module_Layer.VectorLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.WCSElevationLayer"></a>

### Layer.WCSElevationLayer ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
Create a layer for elevation data using WCS protocol  based on a GeoTiling(4, 2)
   with a pixelSize = 33 by default. The only supported format is right now image/x-aaigrid. It is an ASCII 
   format that is easily parsed in Javascript.

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  

* [.WCSElevationLayer](#module_Layer.WCSElevationLayer) ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
    * [new WCSElevationLayer(options)](#new_module_Layer.WCSElevationLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.WCSElevationLayer_new"></a>

#### new WCSElevationLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | <code>AbstractLayer.wcsElevation_configuration</code> | WCSElevation Configuration |

<a name="AbstractLayer+getGlobe"></a>

#### wcsElevationLayer.getGlobe()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### wcsElevationLayer.getID()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### wcsElevationLayer.getName()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### wcsElevationLayer.getAttribution()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### wcsElevationLayer.getCopyrightUrl()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### wcsElevationLayer.getAck()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### wcsElevationLayer.getIcon()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### wcsElevationLayer.getDescription()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### wcsElevationLayer.isVisible()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### wcsElevationLayer.setVisible()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### wcsElevationLayer.getOpacity()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### wcsElevationLayer.setOpacity()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### wcsElevationLayer.getProperties()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### wcsElevationLayer.getType()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### wcsElevationLayer.isPickable()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### wcsElevationLayer.isType()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### wcsElevationLayer.getServices()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### wcsElevationLayer.getCoordinateSystem()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_detach"></a>

#### wcsElevationLayer._detach()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### wcsElevationLayer.getBaseURl()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### wcsElevationLayer.getDataType()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### wcsElevationLayer.getFormat()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### wcsElevationLayer.isDeletable()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### wcsElevationLayer.getColor()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### wcsElevationLayer.getStyle()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### wcsElevationLayer.getAvailableServices()
**Kind**: instance method of [<code>WCSElevationLayer</code>](#module_Layer.WCSElevationLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.WMSElevationLayer"></a>

### Layer.WMSElevationLayer ⇐ <code>WMSLayer</code>
Creates a layer for elevation data using WMS protocol based on a GeoTiling(4, 2)
   with a pixelSize = 33 by default. The only supported format is currently image/x-aaigrid.

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: <code>WMSLayer</code>  

* [.WMSElevationLayer](#module_Layer.WMSElevationLayer) ⇐ <code>WMSLayer</code>
    * [new WMSElevationLayer(options)](#new_module_Layer.WMSElevationLayer_new)
    * [.getUrl(tile)](#WMSLayer+getUrl) ⇒ <code>String</code>
    * [.getBaseURl()](#WMSLayer+getBaseURl)

<a name="new_module_Layer.WMSElevationLayer_new"></a>

#### new WMSElevationLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | <code>AbstractLayer.wmsElevation_configuration</code> | WMSElevation configuration |

<a name="WMSLayer+getUrl"></a>

#### wmsElevationLayer.getUrl(tile) ⇒ <code>String</code>
Returns the url for the given tile

**Kind**: instance method of [<code>WMSElevationLayer</code>](#module_Layer.WMSElevationLayer)  
**Returns**: <code>String</code> - Url  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="WMSLayer+getBaseURl"></a>

#### wmsElevationLayer.getBaseURl()
**Kind**: instance method of [<code>WMSElevationLayer</code>](#module_Layer.WMSElevationLayer)  
<a name="module_Layer.WMSLayer"></a>

### Layer.WMSLayer ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
Creates a layer for imagery data using WMS (Web Map Service) protocol
   based on a GeoTiling(4, 2) with a pixelSize = 256 by default.<br/>
   WMS provides a standard interface for requesting a geospatial map image.
   The standard guarantees that these images can all be overlaid on one another.
   <br/><br/>
   Example of a WMS request<br/>
   <code>
       http://example.com/wms?request=GetMap&service=WMS&version=1.1.1&layers=MyLayer
       &styles=population&srs=EPSG:4326&bbox=-145.15104058007,21.731919794922,-57.154894212888,58.961058642578&
       &width=780&height=330&format=image/png
   </code>

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**See**: [WMS](http://www.opengeospatial.org/standards/wms) standard  

* [.WMSLayer](#module_Layer.WMSLayer) ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
    * [new WMSLayer(options)](#new_module_Layer.WMSLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.WMSLayer_new"></a>

#### new WMSLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>wms_configuration</code>](#AbstractRasterLayer.wms_configuration) | WMS Configuration |

<a name="AbstractLayer+getGlobe"></a>

#### wmsLayer.getGlobe()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### wmsLayer.getID()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### wmsLayer.getName()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### wmsLayer.getAttribution()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### wmsLayer.getCopyrightUrl()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### wmsLayer.getAck()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### wmsLayer.getIcon()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### wmsLayer.getDescription()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### wmsLayer.isVisible()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### wmsLayer.setVisible()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### wmsLayer.getOpacity()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### wmsLayer.setOpacity()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### wmsLayer.getProperties()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### wmsLayer.getType()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### wmsLayer.isPickable()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### wmsLayer.isType()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### wmsLayer.getServices()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### wmsLayer.getCoordinateSystem()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_detach"></a>

#### wmsLayer._detach()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### wmsLayer.getBaseURl()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### wmsLayer.getDataType()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### wmsLayer.getFormat()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### wmsLayer.isDeletable()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### wmsLayer.getColor()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### wmsLayer.getStyle()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### wmsLayer.getAvailableServices()
**Kind**: instance method of [<code>WMSLayer</code>](#module_Layer.WMSLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Layer.WMTSLayer"></a>

### Layer.WMTSLayer ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
Creates a layer for imagery data using WMTS protocol.
   <br/>
   WMTS protocol provides tiles with a resolution of <i>tilePixelSize</i><br/>
   based on a GeoTiling(4, 2)<br/>
   <img src="../doc/images/wmts_tile.png"/><br/>
   <br/
   Example of a WMTS request:
   <code>
           http://example.com/wmts?LAYER=MyLayer1,MyLayer2&
           EXCEPTIONS=text/xml&FORMAT=image/jpeg&SERVICE=WMTS&
           VERSION=1.0.0&REQUEST=GetTile&STYLE=normal&
           TILEMATRIXSET=PM&TILEMATRIX=18&TILEROW=90241&TILECOL=132877&
   </code>
   <br/><br/>
   The parameters of a WMTS server are the following:
   <ul>
       <li><b>TILEMATRIXSET</b>: The name of pyramidal images</li>
       <li><b>TILEMATRIX</b>: The name of the matrix that contains the tile</li>
       <li><b>TILEROW</b>: The line number from the top left corner from the tile</li>
       <li><b>TILECOL</b>: The column number from the top left corner from the tile</li>
   </ul>
   <img src="../doc/images/wmts_pixel.png"/>

**Kind**: static class of [<code>Layer</code>](#module_Layer)  
**Extends**: [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**See**

- [WMTS](http://www.opengeospatial.org/standards/wmts) standard
- [SLD](http://www.opengeospatial.org/standards/sld) standard

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| tilePixelSize | <code>int</code> | <code>256</code> | tile in pixels |
| numberOfLevels | <code>int</code> | <code>21</code> | number of levels |
| version | <code>string</code> | <code>&quot;\&quot;1.0.0\&quot;&quot;</code> | WMS version |
| transparent | <code>string</code> |  |  |
| time | <code>string</code> |  | Time dimension |
| format | <code>string</code> | <code>&quot;\&quot;image/png\&quot;&quot;</code> | output image format |


* [.WMTSLayer](#module_Layer.WMTSLayer) ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
    * [new WMTSLayer(options)](#new_module_Layer.WMTSLayer_new)
    * [.getGlobe()](#AbstractLayer+getGlobe)
    * [.getID()](#AbstractLayer+getID)
    * [.getName()](#AbstractLayer+getName)
    * [.getAttribution()](#AbstractLayer+getAttribution)
    * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
    * [.getAck()](#AbstractLayer+getAck)
    * [.getIcon()](#AbstractLayer+getIcon)
    * [.getDescription()](#AbstractLayer+getDescription)
    * [.isVisible()](#AbstractLayer+isVisible)
    * [.setVisible()](#AbstractLayer+setVisible)
    * [.getOpacity()](#AbstractLayer+getOpacity)
    * [.setOpacity()](#AbstractLayer+setOpacity)
    * [.getProperties()](#AbstractLayer+getProperties)
    * [.getType()](#AbstractLayer+getType)
    * [.isPickable()](#AbstractLayer+isPickable)
    * [.isType()](#AbstractLayer+isType)
    * [.getServices()](#AbstractLayer+getServices)
    * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
    * [._detach()](#AbstractLayer+_detach)
    * [.getBaseURl()](#AbstractLayer+getBaseURl)
    * [.getDataType()](#AbstractLayer+getDataType)
    * [.getFormat()](#AbstractLayer+getFormat)
    * [.isDeletable()](#AbstractLayer+isDeletable)
    * [.getColor()](#AbstractLayer+getColor)
    * [.getStyle()](#AbstractLayer+getStyle)
    * [.getAvailableServices()](#AbstractLayer+getAvailableServices)

<a name="new_module_Layer.WMTSLayer_new"></a>

#### new WMTSLayer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>configuration</code>](#AbstractRasterLayer.configuration) | WMTS configuration |

<a name="AbstractLayer+getGlobe"></a>

#### wmtsLayer.getGlobe()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

#### wmtsLayer.getID()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

#### wmtsLayer.getName()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

#### wmtsLayer.getAttribution()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

#### wmtsLayer.getCopyrightUrl()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

#### wmtsLayer.getAck()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

#### wmtsLayer.getIcon()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

#### wmtsLayer.getDescription()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

#### wmtsLayer.isVisible()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

#### wmtsLayer.setVisible()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

#### wmtsLayer.getOpacity()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

#### wmtsLayer.setOpacity()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

#### wmtsLayer.getProperties()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

#### wmtsLayer.getType()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

#### wmtsLayer.isPickable()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

#### wmtsLayer.isType()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

#### wmtsLayer.getServices()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

#### wmtsLayer.getCoordinateSystem()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_detach"></a>

#### wmtsLayer._detach()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

#### wmtsLayer.getBaseURl()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

#### wmtsLayer.getDataType()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

#### wmtsLayer.getFormat()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

#### wmtsLayer.isDeletable()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

#### wmtsLayer.getColor()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

#### wmtsLayer.getStyle()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

#### wmtsLayer.getAvailableServices()
**Kind**: instance method of [<code>WMTSLayer</code>](#module_Layer.WMTSLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="module_Navigation"></a>

## Navigation
Mizar owns different types of navigation to control the camera on the WebGL scene.
<table border="1">
    <tr>
        <td><img src="../doc/images/nav_astro.png" width="200px"/></td>
        <td>[AstroNavigation](#module_Navigation.AstroNavigation)</td>
        <td>Provides a camera located at the center of the scene. The camera is inside the globe.
        It is used to view the sky</td>
    </tr>
    <tr>
        <td><img src="../doc/images/nav_planet.png" width="200px"/></td>
        <td>[PlanetNavigation](#module_Navigation.PlanetNavigation)</td>
        <td>Provides a camera, located outside the globe and looking at the globe. It is used to view a planet</td>
    </tr>
    <tr>
        <td><img src="../doc/images/nav_flat.png" width="200px"/></td>
        <td>[FlatNavigation](#module_Navigation.FlatNavigation)</td>
        <td>Provides a camera to navigate on a 2D map - Only available in a Planet context</td>
    </tr>
</table>

The camera is automatically instantiated by the context [AbstractContext](#AbstractContext), which is created by client.
Usually, the navigation is in 3D (AstroNavigation or PlanetNavigation). However, in a particular case, when
the client selects a  [Coordinate Reference System](#module_Crs.CoordinateSystemFactory) with a
[projection](#module_Crs.ProjectedCrs), the [FlatNavigation](#module_Navigation.FlatNavigation) is selected.<br/>

Then the client can control the navigation by its [interface](#Navigation)

<p><p>
In addition, the navigation is controlled by the user with the help of devices : keyboard, touch, mouse.
When creating the Mizar instance, the user can define a list of supported devices to be able to control the
navigation by these devices. By default, the [MouseNavigationHandler](#module_Navigation.MouseNavigationHandler)
and [KeyboardNavigationHandler](#module_Navigation.KeyboardNavigationHandler) are set up.
When the parameter <i>isMobile</i> is set to true in [Mizar](#Mizar) options, then the
[TouchNavigationHandler](#module_Navigation.TouchNavigationHandler) is set up

<p>

**Implements**: [<code>Navigation</code>](#Navigation)  
**Todo**

- [ ] Créer un tuto pour montrer les principales méthodes de Navigation et le changement de 3D <--> 2D


* [Navigation](#module_Navigation)
    * [.AstroNavigation](#module_Navigation.AstroNavigation) ⇐ [<code>AbstractNavigation</code>](#AbstractNavigation)
        * [new AstroNavigation(ctx, options)](#new_module_Navigation.AstroNavigation_new)
        * [.getType()](#AbstractNavigation+getType) ⇒ <code>string</code>
        * [.getOptions()](#AbstractNavigation+getOptions) ⇒ <code>Object</code>
        * [.start()](#AbstractNavigation+start)
        * [.stop()](#AbstractNavigation+stop)
        * [.stopAnimations()](#AbstractNavigation+stopAnimations)
        * [.getFov()](#AbstractNavigation+getFov) ⇒ <code>Array.&lt;float&gt;</code>
        * [.getCenter()](#AbstractNavigation+getCenter) ⇒ <code>Array.&lt;float&gt;</code>
        * *[.rotate(dx, dy)](#AbstractNavigation+rotate)*
        * *[.pan(dx, dy)](#AbstractNavigation+pan)*
        * *[.zoom(delta, scale)](#AbstractNavigation+zoom)*
        * *[.zoomTo(geoPos, options)](#AbstractNavigation+zoomTo)*
        * *[.computeViewMatrix()](#AbstractNavigation+computeViewMatrix)*
        * [.toViewMatrix(mat, fov, duration, callback)](#AbstractNavigation+toViewMatrix)
        * [.getRenderContext()](#AbstractNavigation+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
        * [.setRenderContext(renderContext)](#AbstractNavigation+setRenderContext)
    * [.FlatNavigation](#module_Navigation.FlatNavigation) ⇐ [<code>AbstractNavigation</code>](#AbstractNavigation)
        * [new FlatNavigation(ctx, options)](#new_module_Navigation.FlatNavigation_new)
        * [.getType()](#AbstractNavigation+getType) ⇒ <code>string</code>
        * [.getOptions()](#AbstractNavigation+getOptions) ⇒ <code>Object</code>
        * [.start()](#AbstractNavigation+start)
        * [.stop()](#AbstractNavigation+stop)
        * [.stopAnimations()](#AbstractNavigation+stopAnimations)
        * [.getFov()](#AbstractNavigation+getFov) ⇒ <code>Array.&lt;float&gt;</code>
        * [.getCenter()](#AbstractNavigation+getCenter) ⇒ <code>Array.&lt;float&gt;</code>
        * *[.rotate(dx, dy)](#AbstractNavigation+rotate)*
        * *[.pan(dx, dy)](#AbstractNavigation+pan)*
        * *[.zoom(delta, scale)](#AbstractNavigation+zoom)*
        * *[.zoomTo(geoPos, options)](#AbstractNavigation+zoomTo)*
        * *[.computeViewMatrix()](#AbstractNavigation+computeViewMatrix)*
        * [.toViewMatrix(mat, fov, duration, callback)](#AbstractNavigation+toViewMatrix)
        * [.getRenderContext()](#AbstractNavigation+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
        * [.setRenderContext(renderContext)](#AbstractNavigation+setRenderContext)
    * [.GoogleMouseNavigationHandler](#module_Navigation.GoogleMouseNavigationHandler)
        * [new GoogleMouseNavigationHandler(options)](#new_module_Navigation.GoogleMouseNavigationHandler_new)
    * [.KeyboardNavigationHandler](#module_Navigation.KeyboardNavigationHandler)
        * [new KeyboardNavigationHandler(options)](#new_module_Navigation.KeyboardNavigationHandler_new)
    * [.MouseNavigationHandler](#module_Navigation.MouseNavigationHandler)
        * [new MouseNavigationHandler(options)](#new_module_Navigation.MouseNavigationHandler_new)
    * [.NavigationFactory](#module_Navigation.NavigationFactory)
        * [.create(type, ctx, options)](#module_Navigation.NavigationFactory.create) ⇒ [<code>Navigation</code>](#Navigation)
    * [.NavigationHandlerFactory](#module_Navigation.NavigationHandlerFactory)
        * [.create(type, options)](#module_Navigation.NavigationHandlerFactory.create) ⇒ <code>Object</code>
    * [.PlanetNavigation](#module_Navigation.PlanetNavigation) ⇐ [<code>AbstractNavigation</code>](#AbstractNavigation)
        * [new PlanetNavigation(ctx, options)](#new_module_Navigation.PlanetNavigation_new)
        * [.getType()](#AbstractNavigation+getType) ⇒ <code>string</code>
        * [.getOptions()](#AbstractNavigation+getOptions) ⇒ <code>Object</code>
        * [.start()](#AbstractNavigation+start)
        * [.stop()](#AbstractNavigation+stop)
        * [.stopAnimations()](#AbstractNavigation+stopAnimations)
        * [.getFov()](#AbstractNavigation+getFov) ⇒ <code>Array.&lt;float&gt;</code>
        * [.getCenter()](#AbstractNavigation+getCenter) ⇒ <code>Array.&lt;float&gt;</code>
        * *[.rotate(dx, dy)](#AbstractNavigation+rotate)*
        * *[.pan(dx, dy)](#AbstractNavigation+pan)*
        * *[.zoom(delta, scale)](#AbstractNavigation+zoom)*
        * *[.zoomTo(geoPos, options)](#AbstractNavigation+zoomTo)*
        * *[.computeViewMatrix()](#AbstractNavigation+computeViewMatrix)*
        * [.toViewMatrix(mat, fov, duration, callback)](#AbstractNavigation+toViewMatrix)
        * [.getRenderContext()](#AbstractNavigation+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
        * [.setRenderContext(renderContext)](#AbstractNavigation+setRenderContext)
    * [.TouchNavigationHandler](#module_Navigation.TouchNavigationHandler)
        * [new TouchNavigationHandler(options)](#new_module_Navigation.TouchNavigationHandler_new)

<a name="module_Navigation.AstroNavigation"></a>

### Navigation.AstroNavigation ⇐ [<code>AbstractNavigation</code>](#AbstractNavigation)
<table border="0">
    <tr>
        <td><img src="../doc/images/nav_astro.png" width="200px"/></td>
        <td>Provides a camera located at the center of the scene. The camera is inside the globe.
        It is used to view the sky.</td>
    </tr>
</table>
When an <i>initFov</i> is provided out the range [<i>minFov</i>, <i>maxFov</i>], the range
[<i>minFov</i>, <i>maxFov</i>] is updated with the value of <i>initFov</i>.

**Kind**: static class of [<code>Navigation</code>](#module_Navigation)  
**Extends**: [<code>AbstractNavigation</code>](#AbstractNavigation)  

* [.AstroNavigation](#module_Navigation.AstroNavigation) ⇐ [<code>AbstractNavigation</code>](#AbstractNavigation)
    * [new AstroNavigation(ctx, options)](#new_module_Navigation.AstroNavigation_new)
    * [.getType()](#AbstractNavigation+getType) ⇒ <code>string</code>
    * [.getOptions()](#AbstractNavigation+getOptions) ⇒ <code>Object</code>
    * [.start()](#AbstractNavigation+start)
    * [.stop()](#AbstractNavigation+stop)
    * [.stopAnimations()](#AbstractNavigation+stopAnimations)
    * [.getFov()](#AbstractNavigation+getFov) ⇒ <code>Array.&lt;float&gt;</code>
    * [.getCenter()](#AbstractNavigation+getCenter) ⇒ <code>Array.&lt;float&gt;</code>
    * *[.rotate(dx, dy)](#AbstractNavigation+rotate)*
    * *[.pan(dx, dy)](#AbstractNavigation+pan)*
    * *[.zoom(delta, scale)](#AbstractNavigation+zoom)*
    * *[.zoomTo(geoPos, options)](#AbstractNavigation+zoomTo)*
    * *[.computeViewMatrix()](#AbstractNavigation+computeViewMatrix)*
    * [.toViewMatrix(mat, fov, duration, callback)](#AbstractNavigation+toViewMatrix)
    * [.getRenderContext()](#AbstractNavigation+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
    * [.setRenderContext(renderContext)](#AbstractNavigation+setRenderContext)

<a name="new_module_Navigation.AstroNavigation_new"></a>

#### new AstroNavigation(ctx, options)

| Param | Type | Description |
| --- | --- | --- |
| ctx | <code>SkyContext</code> | Sky context |
| options | [<code>astro_configuration</code>](#AbstractNavigation.astro_configuration) | navigation configuration |

<a name="AbstractNavigation+getType"></a>

#### astroNavigation.getType() ⇒ <code>string</code>
Returns the [type](TYPE) of navigation.
The type can take one of the following value : AstroNavigation, FlatNavigation, PlanetNavigation

**Kind**: instance method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>getType</code>](#Navigation+getType)  
**Returns**: <code>string</code> - the name of the navigation class, which is used  
<a name="AbstractNavigation+getOptions"></a>

#### astroNavigation.getOptions() ⇒ <code>Object</code>
Returns the navigation's options given at the initialisation.

**Kind**: instance method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>getOptions</code>](#Navigation+getOptions)  
**Returns**: <code>Object</code> - Options  
<a name="AbstractNavigation+start"></a>

#### astroNavigation.start()
Starts the navigation.

**Kind**: instance method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>start</code>](#Navigation+start)  
<a name="AbstractNavigation+stop"></a>

#### astroNavigation.stop()
Stops the navigation.

**Kind**: instance method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>stop</code>](#Navigation+stop)  
<a name="AbstractNavigation+stopAnimations"></a>

#### astroNavigation.stopAnimations()
Stops the animations.

**Kind**: instance method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>stopAnimations</code>](#Navigation+stopAnimations)  
<a name="AbstractNavigation+getFov"></a>

#### astroNavigation.getFov() ⇒ <code>Array.&lt;float&gt;</code>
Returns the field of view in decimal degree.

**Kind**: instance method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>getFov</code>](#Navigation+getFov)  
**Returns**: <code>Array.&lt;float&gt;</code> - the Field of view [fov along width, fov along height]  
<a name="AbstractNavigation+getCenter"></a>

#### astroNavigation.getCenter() ⇒ <code>Array.&lt;float&gt;</code>
Returns the center of the field of view.

**Kind**: instance method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>getCenter</code>](#Navigation+getCenter)  
**Returns**: <code>Array.&lt;float&gt;</code> - the center in decimal degree of the field of view [longitude, latitude]  
<a name="AbstractNavigation+rotate"></a>

#### *astroNavigation.rotate(dx, dy)*
Rotates the camera.

**Kind**: instance abstract method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>rotate</code>](#Navigation+rotate)  

| Param | Type | Description |
| --- | --- | --- |
| dx | <code>float</code> | Window delta x |
| dy | <code>float</code> | Window delta y |

<a name="AbstractNavigation+pan"></a>

#### *astroNavigation.pan(dx, dy)*
Pans the camera to a direction up/down or left/right with the same distance from the object

**Kind**: instance abstract method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>pan</code>](#Navigation+pan)  

| Param | Type | Description |
| --- | --- | --- |
| dx | <code>float</code> | Window direction left/right |
| dy | <code>float</code> | Window direction up/down |

<a name="AbstractNavigation+zoom"></a>

#### *astroNavigation.zoom(delta, scale)*
Applies zooming.

**Kind**: instance abstract method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>zoom</code>](#Navigation+zoom)  

| Param | Type | Description |
| --- | --- | --- |
| delta | <code>float</code> | Delta zoom |
| scale | <code>float</code> | Scale |

<a name="AbstractNavigation+zoomTo"></a>

#### *astroNavigation.zoomTo(geoPos, options)*
Zooms to a 2D position (longitude, latitude).

**Kind**: instance abstract method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>zoomTo</code>](#Navigation+zoomTo)  

| Param | Type | Description |
| --- | --- | --- |
| geoPos | <code>Array.&lt;float&gt;</code> | spatial position in decimal degree [longitude, latitude] |
| options | <code>Object</code> | options for zoomTo |

<a name="AbstractNavigation+computeViewMatrix"></a>

#### *astroNavigation.computeViewMatrix()*
Computes the view matrix

**Kind**: instance abstract method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>computeViewMatrix</code>](#Navigation+computeViewMatrix)  
<a name="AbstractNavigation+toViewMatrix"></a>

#### astroNavigation.toViewMatrix(mat, fov, duration, callback)
Basic animation from current view matrix to the given one

**Kind**: instance method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>toViewMatrix</code>](#Navigation+toViewMatrix)  

| Param | Type | Description |
| --- | --- | --- |
| mat | <code>Array.&lt;Object&gt;</code> | Destination view matrix (array of 16) |
| fov | <code>int</code> | Final zooming fov in degrees |
| duration | <code>int</code> | Duration of animation in milliseconds |
| callback | [<code>navigationCallback</code>](#navigationCallback) | Callback at the end of animation |

<a name="AbstractNavigation+getRenderContext"></a>

#### astroNavigation.getRenderContext() ⇒ [<code>RenderContext</code>](#RenderContext)
Returns the rendering context.

**Kind**: instance method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>getRenderContext</code>](#Navigation+getRenderContext)  
**Returns**: [<code>RenderContext</code>](#RenderContext) - the rendering context  
<a name="AbstractNavigation+setRenderContext"></a>

#### astroNavigation.setRenderContext(renderContext)
Sets the rendering context

**Kind**: instance method of [<code>AstroNavigation</code>](#module_Navigation.AstroNavigation)  
**Implements**: [<code>setRenderContext</code>](#Navigation+setRenderContext)  

| Param | Type | Description |
| --- | --- | --- |
| renderContext | [<code>RenderContext</code>](#RenderContext) | the rendering context to set |

<a name="module_Navigation.FlatNavigation"></a>

### Navigation.FlatNavigation ⇐ [<code>AbstractNavigation</code>](#AbstractNavigation)
<table border="0">
    <tr>
        <td><img src="../doc/images/nav_flat.png" width="200px"/></td>
        <td>Provides a camera to navigate on a 2D map - Only available in a Planet context</td>
    </tr>
</table>

**Kind**: static class of [<code>Navigation</code>](#module_Navigation)  
**Extends**: [<code>AbstractNavigation</code>](#AbstractNavigation)  

* [.FlatNavigation](#module_Navigation.FlatNavigation) ⇐ [<code>AbstractNavigation</code>](#AbstractNavigation)
    * [new FlatNavigation(ctx, options)](#new_module_Navigation.FlatNavigation_new)
    * [.getType()](#AbstractNavigation+getType) ⇒ <code>string</code>
    * [.getOptions()](#AbstractNavigation+getOptions) ⇒ <code>Object</code>
    * [.start()](#AbstractNavigation+start)
    * [.stop()](#AbstractNavigation+stop)
    * [.stopAnimations()](#AbstractNavigation+stopAnimations)
    * [.getFov()](#AbstractNavigation+getFov) ⇒ <code>Array.&lt;float&gt;</code>
    * [.getCenter()](#AbstractNavigation+getCenter) ⇒ <code>Array.&lt;float&gt;</code>
    * *[.rotate(dx, dy)](#AbstractNavigation+rotate)*
    * *[.pan(dx, dy)](#AbstractNavigation+pan)*
    * *[.zoom(delta, scale)](#AbstractNavigation+zoom)*
    * *[.zoomTo(geoPos, options)](#AbstractNavigation+zoomTo)*
    * *[.computeViewMatrix()](#AbstractNavigation+computeViewMatrix)*
    * [.toViewMatrix(mat, fov, duration, callback)](#AbstractNavigation+toViewMatrix)
    * [.getRenderContext()](#AbstractNavigation+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
    * [.setRenderContext(renderContext)](#AbstractNavigation+setRenderContext)

<a name="new_module_Navigation.FlatNavigation_new"></a>

#### new FlatNavigation(ctx, options)

| Param | Type | Description |
| --- | --- | --- |
| ctx | <code>PlanetContext</code> | Planet context |
| options | [<code>flat_configuration</code>](#AbstractNavigation.flat_configuration) | Flat navigation configuration |

<a name="AbstractNavigation+getType"></a>

#### flatNavigation.getType() ⇒ <code>string</code>
Returns the [type](TYPE) of navigation.
The type can take one of the following value : AstroNavigation, FlatNavigation, PlanetNavigation

**Kind**: instance method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>getType</code>](#Navigation+getType)  
**Returns**: <code>string</code> - the name of the navigation class, which is used  
<a name="AbstractNavigation+getOptions"></a>

#### flatNavigation.getOptions() ⇒ <code>Object</code>
Returns the navigation's options given at the initialisation.

**Kind**: instance method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>getOptions</code>](#Navigation+getOptions)  
**Returns**: <code>Object</code> - Options  
<a name="AbstractNavigation+start"></a>

#### flatNavigation.start()
Starts the navigation.

**Kind**: instance method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>start</code>](#Navigation+start)  
<a name="AbstractNavigation+stop"></a>

#### flatNavigation.stop()
Stops the navigation.

**Kind**: instance method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>stop</code>](#Navigation+stop)  
<a name="AbstractNavigation+stopAnimations"></a>

#### flatNavigation.stopAnimations()
Stops the animations.

**Kind**: instance method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>stopAnimations</code>](#Navigation+stopAnimations)  
<a name="AbstractNavigation+getFov"></a>

#### flatNavigation.getFov() ⇒ <code>Array.&lt;float&gt;</code>
Returns the field of view in decimal degree.

**Kind**: instance method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>getFov</code>](#Navigation+getFov)  
**Returns**: <code>Array.&lt;float&gt;</code> - the Field of view [fov along width, fov along height]  
<a name="AbstractNavigation+getCenter"></a>

#### flatNavigation.getCenter() ⇒ <code>Array.&lt;float&gt;</code>
Returns the center of the field of view.

**Kind**: instance method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>getCenter</code>](#Navigation+getCenter)  
**Returns**: <code>Array.&lt;float&gt;</code> - the center in decimal degree of the field of view [longitude, latitude]  
<a name="AbstractNavigation+rotate"></a>

#### *flatNavigation.rotate(dx, dy)*
Rotates the camera.

**Kind**: instance abstract method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>rotate</code>](#Navigation+rotate)  

| Param | Type | Description |
| --- | --- | --- |
| dx | <code>float</code> | Window delta x |
| dy | <code>float</code> | Window delta y |

<a name="AbstractNavigation+pan"></a>

#### *flatNavigation.pan(dx, dy)*
Pans the camera to a direction up/down or left/right with the same distance from the object

**Kind**: instance abstract method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>pan</code>](#Navigation+pan)  

| Param | Type | Description |
| --- | --- | --- |
| dx | <code>float</code> | Window direction left/right |
| dy | <code>float</code> | Window direction up/down |

<a name="AbstractNavigation+zoom"></a>

#### *flatNavigation.zoom(delta, scale)*
Applies zooming.

**Kind**: instance abstract method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>zoom</code>](#Navigation+zoom)  

| Param | Type | Description |
| --- | --- | --- |
| delta | <code>float</code> | Delta zoom |
| scale | <code>float</code> | Scale |

<a name="AbstractNavigation+zoomTo"></a>

#### *flatNavigation.zoomTo(geoPos, options)*
Zooms to a 2D position (longitude, latitude).

**Kind**: instance abstract method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>zoomTo</code>](#Navigation+zoomTo)  

| Param | Type | Description |
| --- | --- | --- |
| geoPos | <code>Array.&lt;float&gt;</code> | spatial position in decimal degree [longitude, latitude] |
| options | <code>Object</code> | options for zoomTo |

<a name="AbstractNavigation+computeViewMatrix"></a>

#### *flatNavigation.computeViewMatrix()*
Computes the view matrix

**Kind**: instance abstract method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>computeViewMatrix</code>](#Navigation+computeViewMatrix)  
<a name="AbstractNavigation+toViewMatrix"></a>

#### flatNavigation.toViewMatrix(mat, fov, duration, callback)
Basic animation from current view matrix to the given one

**Kind**: instance method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>toViewMatrix</code>](#Navigation+toViewMatrix)  

| Param | Type | Description |
| --- | --- | --- |
| mat | <code>Array.&lt;Object&gt;</code> | Destination view matrix (array of 16) |
| fov | <code>int</code> | Final zooming fov in degrees |
| duration | <code>int</code> | Duration of animation in milliseconds |
| callback | [<code>navigationCallback</code>](#navigationCallback) | Callback at the end of animation |

<a name="AbstractNavigation+getRenderContext"></a>

#### flatNavigation.getRenderContext() ⇒ [<code>RenderContext</code>](#RenderContext)
Returns the rendering context.

**Kind**: instance method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>getRenderContext</code>](#Navigation+getRenderContext)  
**Returns**: [<code>RenderContext</code>](#RenderContext) - the rendering context  
<a name="AbstractNavigation+setRenderContext"></a>

#### flatNavigation.setRenderContext(renderContext)
Sets the rendering context

**Kind**: instance method of [<code>FlatNavigation</code>](#module_Navigation.FlatNavigation)  
**Implements**: [<code>setRenderContext</code>](#Navigation+setRenderContext)  

| Param | Type | Description |
| --- | --- | --- |
| renderContext | [<code>RenderContext</code>](#RenderContext) | the rendering context to set |

<a name="module_Navigation.GoogleMouseNavigationHandler"></a>

### Navigation.GoogleMouseNavigationHandler
GoogleMouseNavigationHandler constructor

**Kind**: static class of [<code>Navigation</code>](#module_Navigation)  
<a name="new_module_Navigation.GoogleMouseNavigationHandler_new"></a>

#### new GoogleMouseNavigationHandler(options)

| Param | Type |
| --- | --- |
| options | [<code>googleMouse_configuration</code>](#AbstractNavigation.googleMouse_configuration) | 

<a name="module_Navigation.KeyboardNavigationHandler"></a>

### Navigation.KeyboardNavigationHandler
KeyboardNavigationHandler constructor.<br/>
The keyboard shortcuts are the following :
<ul>
    <li><i>space bar</i> : Stop all animations when an event is received</li>
    <li><i>+</i> : zoom in the camera</li>
    <li><i>-</i> : zoom out the camera</li>
    <li><i>Left arrow</i> : pan the camera left</li>
    <li><i>shift + left arrow</i> : rotate the camera counterclockwise</li>
    <li><i>Right arrow</i> : pan the camera right</li>
    <li><i>shift + right arrow</i> : rotate the camera clockwise</li>
    <li><i>Up arrow</i> : pan the camera up</li>
    <li><i>shift + up arrow</i> : rotate the camera up</li>
    <li><i>Down arrow</i> : pan the camera down</li>
    <li><i>shift + down arrow</i> : rotate the camera down</li>
</ul>

**Kind**: static class of [<code>Navigation</code>](#module_Navigation)  
<a name="new_module_Navigation.KeyboardNavigationHandler_new"></a>

#### new KeyboardNavigationHandler(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>keyboard_configuration</code>](#AbstractNavigation.keyboard_configuration) | Keyboard navigation configuration |

<a name="module_Navigation.MouseNavigationHandler"></a>

### Navigation.MouseNavigationHandler
Mouse_navigationHandler constructor.<br/>
The mouse movements are the following :
<ul>
    <li><i>Wheel up</i> : zoom in the camera</li>
    <li><i>Wheel down</i> : zoom out the camera</li>
    <li><i>Click left+Ri + left mouse</i> : pan the camera right</li>
    <li><i>Wheel press + left mouse</i> : rotate the camera counterclockwise</li>
    <li><i>Click left + right mouse</i> : pan the camera left</li>
    <li><i>Wheel press + right arrow</i> : rotate the camera clockwise</li>
    <li><i>Click left + up mouse</i> : pan the camera down</li>
    <li><i>Wheel press + up mouse</i> : rotate the camera down</li>
    <li><i>Click left + down mouse</i> : pan the camera up</li>
    <li><i>Wheel press + down mouse</i> : rotate the camera up</li>
</ul>

**Kind**: static class of [<code>Navigation</code>](#module_Navigation)  
<a name="new_module_Navigation.MouseNavigationHandler_new"></a>

#### new MouseNavigationHandler(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>mouse_configuration</code>](#AbstractNavigation.mouse_configuration) | Mouse navigation configuration |

<a name="module_Navigation.NavigationFactory"></a>

### Navigation.NavigationFactory
Factory to control the camera.

**Kind**: static class of [<code>Navigation</code>](#module_Navigation)  
<a name="module_Navigation.NavigationFactory.create"></a>

#### NavigationFactory.create(type, ctx, options) ⇒ [<code>Navigation</code>](#Navigation)
Mizar owns different types of navigation to control the camera on the WebGL scene.
This class allows to create a navigation based on its type (e.g Astro, Flat, Sky).
<table border="1">
    <tr>
        <td><img src="../doc/images/nav_astro.png" width="200px"/></td>
        <td>[AstroNavigation](#module_Navigation.AstroNavigation)</td>
        <td>Provides a camera located at the center of the scene. The camera is inside the globe.
        It is used to view the sky</td>
    </tr>
    <tr>
        <td><img src="../doc/images/nav_planet.png" width="200px"/></td>
        <td>[PlanetNavigation](#module_Navigation.PlanetNavigation)</td>
        <td>Provides a camera, located outside the globe and looking at the globe. It is used to view a planet</td>
    </tr>
    <tr>
        <td><img src="../doc/images/nav_flat.png" width="200px"/></td>
        <td>[FlatNavigation](#module_Navigation.FlatNavigation)</td>
        <td>Provides a camera to navigate on a 2D map - Only available in a Planet context</td>
    </tr>
</table>

**Kind**: static method of [<code>NavigationFactory</code>](#module_Navigation.NavigationFactory)  
**Returns**: [<code>Navigation</code>](#Navigation) - navigation  
**Throws**:

- <code>RangeError</code> Type not valid - a valid type is included in the list [NAVIGATION](#NAVIGATION)

**See**

- [PlanetNavigation](#module_Navigation.PlanetNavigation) - Control the camera and turn around the globe, wich is located
at the center of the webGL scene.
- [AstroNavigation](#module_Navigation.AstroNavigation) - Control the camera at the center of the scene. The camera is inside the globe
- [FlatNavigation](#module_Navigation.FlatNavigation) - Control the camera. The camera look at the 2D projection


| Param | Type | Description |
| --- | --- | --- |
| type | [<code>NAVIGATION</code>](#NAVIGATION) | the type of navigation |
| ctx | [<code>AbstractContext</code>](#AbstractContext) | The context where the camera look at |
| options | [<code>astro_configuration</code>](#AbstractNavigation.astro_configuration) \| [<code>planet_configuration</code>](#AbstractNavigation.planet_configuration) \| [<code>flat_configuration</code>](#AbstractNavigation.flat_configuration) | see the navigations. |

<a name="module_Navigation.NavigationHandlerFactory"></a>

### Navigation.NavigationHandlerFactory
Factory to create a device for the control of the camera.

**Kind**: static class of [<code>Navigation</code>](#module_Navigation)  
<a name="module_Navigation.NavigationHandlerFactory.create"></a>

#### NavigationHandlerFactory.create(type, options) ⇒ <code>Object</code>
Creates a specific navigation based on its type (e.g Astro, Flat, Sky).

**Kind**: static method of [<code>NavigationHandlerFactory</code>](#module_Navigation.NavigationHandlerFactory)  
**Returns**: <code>Object</code> - one of the handler  
**Throws**:

- <code>RangeError</code> Type not valid - a valid type is included in the list [HANDLER](#HANDLER)

**See**

- [GoogleMouseNavigationHandler](GoogleMouseNavigationHandler) - Control the camera with mouse as Google movement
- [KeyboardNavigationHandler](KeyboardNavigationHandler) - Control the camera with the keyboard
- [MouseNavigationHandler](MouseNavigationHandler) - Control the camera with the mouse
- [TouchNavigationHandler](TouchNavigationHandler) - Control the camera with the smartphone


| Param | Type | Description |
| --- | --- | --- |
| type | [<code>HANDLER</code>](#HANDLER) | the type of navigation |
| options | [<code>touch_configuration</code>](#AbstractNavigation.touch_configuration) \| [<code>mouse_configuration</code>](#AbstractNavigation.mouse_configuration) \| [<code>googleMouse_configuration</code>](#AbstractNavigation.googleMouse_configuration) \| [<code>keyboard_configuration</code>](#AbstractNavigation.keyboard_configuration) | see the handlers. |

<a name="module_Navigation.PlanetNavigation"></a>

### Navigation.PlanetNavigation ⇐ [<code>AbstractNavigation</code>](#AbstractNavigation)
<table border="0">
    <tr>
        <td><img src="../doc/images/nav_planet.png" width="200px"/></td>
        <td>Provides a camera, located outside the globe and looking at the globe. It is used to view a planet</td>
    </tr>
</table>
At initialisation, the distance of the camera is maxDistance

**Kind**: static class of [<code>Navigation</code>](#module_Navigation)  
**Extends**: [<code>AbstractNavigation</code>](#AbstractNavigation)  

* [.PlanetNavigation](#module_Navigation.PlanetNavigation) ⇐ [<code>AbstractNavigation</code>](#AbstractNavigation)
    * [new PlanetNavigation(ctx, options)](#new_module_Navigation.PlanetNavigation_new)
    * [.getType()](#AbstractNavigation+getType) ⇒ <code>string</code>
    * [.getOptions()](#AbstractNavigation+getOptions) ⇒ <code>Object</code>
    * [.start()](#AbstractNavigation+start)
    * [.stop()](#AbstractNavigation+stop)
    * [.stopAnimations()](#AbstractNavigation+stopAnimations)
    * [.getFov()](#AbstractNavigation+getFov) ⇒ <code>Array.&lt;float&gt;</code>
    * [.getCenter()](#AbstractNavigation+getCenter) ⇒ <code>Array.&lt;float&gt;</code>
    * *[.rotate(dx, dy)](#AbstractNavigation+rotate)*
    * *[.pan(dx, dy)](#AbstractNavigation+pan)*
    * *[.zoom(delta, scale)](#AbstractNavigation+zoom)*
    * *[.zoomTo(geoPos, options)](#AbstractNavigation+zoomTo)*
    * *[.computeViewMatrix()](#AbstractNavigation+computeViewMatrix)*
    * [.toViewMatrix(mat, fov, duration, callback)](#AbstractNavigation+toViewMatrix)
    * [.getRenderContext()](#AbstractNavigation+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
    * [.setRenderContext(renderContext)](#AbstractNavigation+setRenderContext)

<a name="new_module_Navigation.PlanetNavigation_new"></a>

#### new PlanetNavigation(ctx, options)

| Param | Type | Description |
| --- | --- | --- |
| ctx | <code>PlanetContext</code> | Planet context |
| options | [<code>planet_configuration</code>](#AbstractNavigation.planet_configuration) | Planet navigation configuration |

<a name="AbstractNavigation+getType"></a>

#### planetNavigation.getType() ⇒ <code>string</code>
Returns the [type](TYPE) of navigation.
The type can take one of the following value : AstroNavigation, FlatNavigation, PlanetNavigation

**Kind**: instance method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>getType</code>](#Navigation+getType)  
**Returns**: <code>string</code> - the name of the navigation class, which is used  
<a name="AbstractNavigation+getOptions"></a>

#### planetNavigation.getOptions() ⇒ <code>Object</code>
Returns the navigation's options given at the initialisation.

**Kind**: instance method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>getOptions</code>](#Navigation+getOptions)  
**Returns**: <code>Object</code> - Options  
<a name="AbstractNavigation+start"></a>

#### planetNavigation.start()
Starts the navigation.

**Kind**: instance method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>start</code>](#Navigation+start)  
<a name="AbstractNavigation+stop"></a>

#### planetNavigation.stop()
Stops the navigation.

**Kind**: instance method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>stop</code>](#Navigation+stop)  
<a name="AbstractNavigation+stopAnimations"></a>

#### planetNavigation.stopAnimations()
Stops the animations.

**Kind**: instance method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>stopAnimations</code>](#Navigation+stopAnimations)  
<a name="AbstractNavigation+getFov"></a>

#### planetNavigation.getFov() ⇒ <code>Array.&lt;float&gt;</code>
Returns the field of view in decimal degree.

**Kind**: instance method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>getFov</code>](#Navigation+getFov)  
**Returns**: <code>Array.&lt;float&gt;</code> - the Field of view [fov along width, fov along height]  
<a name="AbstractNavigation+getCenter"></a>

#### planetNavigation.getCenter() ⇒ <code>Array.&lt;float&gt;</code>
Returns the center of the field of view.

**Kind**: instance method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>getCenter</code>](#Navigation+getCenter)  
**Returns**: <code>Array.&lt;float&gt;</code> - the center in decimal degree of the field of view [longitude, latitude]  
<a name="AbstractNavigation+rotate"></a>

#### *planetNavigation.rotate(dx, dy)*
Rotates the camera.

**Kind**: instance abstract method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>rotate</code>](#Navigation+rotate)  

| Param | Type | Description |
| --- | --- | --- |
| dx | <code>float</code> | Window delta x |
| dy | <code>float</code> | Window delta y |

<a name="AbstractNavigation+pan"></a>

#### *planetNavigation.pan(dx, dy)*
Pans the camera to a direction up/down or left/right with the same distance from the object

**Kind**: instance abstract method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>pan</code>](#Navigation+pan)  

| Param | Type | Description |
| --- | --- | --- |
| dx | <code>float</code> | Window direction left/right |
| dy | <code>float</code> | Window direction up/down |

<a name="AbstractNavigation+zoom"></a>

#### *planetNavigation.zoom(delta, scale)*
Applies zooming.

**Kind**: instance abstract method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>zoom</code>](#Navigation+zoom)  

| Param | Type | Description |
| --- | --- | --- |
| delta | <code>float</code> | Delta zoom |
| scale | <code>float</code> | Scale |

<a name="AbstractNavigation+zoomTo"></a>

#### *planetNavigation.zoomTo(geoPos, options)*
Zooms to a 2D position (longitude, latitude).

**Kind**: instance abstract method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>zoomTo</code>](#Navigation+zoomTo)  

| Param | Type | Description |
| --- | --- | --- |
| geoPos | <code>Array.&lt;float&gt;</code> | spatial position in decimal degree [longitude, latitude] |
| options | <code>Object</code> | options for zoomTo |

<a name="AbstractNavigation+computeViewMatrix"></a>

#### *planetNavigation.computeViewMatrix()*
Computes the view matrix

**Kind**: instance abstract method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>computeViewMatrix</code>](#Navigation+computeViewMatrix)  
<a name="AbstractNavigation+toViewMatrix"></a>

#### planetNavigation.toViewMatrix(mat, fov, duration, callback)
Basic animation from current view matrix to the given one

**Kind**: instance method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>toViewMatrix</code>](#Navigation+toViewMatrix)  

| Param | Type | Description |
| --- | --- | --- |
| mat | <code>Array.&lt;Object&gt;</code> | Destination view matrix (array of 16) |
| fov | <code>int</code> | Final zooming fov in degrees |
| duration | <code>int</code> | Duration of animation in milliseconds |
| callback | [<code>navigationCallback</code>](#navigationCallback) | Callback at the end of animation |

<a name="AbstractNavigation+getRenderContext"></a>

#### planetNavigation.getRenderContext() ⇒ [<code>RenderContext</code>](#RenderContext)
Returns the rendering context.

**Kind**: instance method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>getRenderContext</code>](#Navigation+getRenderContext)  
**Returns**: [<code>RenderContext</code>](#RenderContext) - the rendering context  
<a name="AbstractNavigation+setRenderContext"></a>

#### planetNavigation.setRenderContext(renderContext)
Sets the rendering context

**Kind**: instance method of [<code>PlanetNavigation</code>](#module_Navigation.PlanetNavigation)  
**Implements**: [<code>setRenderContext</code>](#Navigation+setRenderContext)  

| Param | Type | Description |
| --- | --- | --- |
| renderContext | [<code>RenderContext</code>](#RenderContext) | the rendering context to set |

<a name="module_Navigation.TouchNavigationHandler"></a>

### Navigation.TouchNavigationHandler
TouchNavigationHandler constructor

**Kind**: static class of [<code>Navigation</code>](#module_Navigation)  
<a name="new_module_Navigation.TouchNavigationHandler_new"></a>

#### new TouchNavigationHandler(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>touch_configuration</code>](#AbstractNavigation.touch_configuration) | Touch navigation configuration |

<a name="module_Projection"></a>

## Projection
Mizar owns different types of projection, which is used to represent a planet on a 2D map.
<table border="1">
    <tr>
        <td><img src="../doc/images/aitoff.png" width="200px"/></td>
        <td>[AitoffProjection](#module_Projection.AitoffProjection)</td>
        <td>Provides a AITOFF projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/august.png" width="200px"/></td>
        <td>[AugustProjection](#module_Projection.AugustProjection)</td>
        <td>Provides an august projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/azimuth.png" width="200px"/></td>
        <td>[AzimuthProjection](#module_Projection.AzimuthProjection)</td>
        <td>Provides an azimuth projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/mercator.png" width="200px"/></td>
        <td>[MercatorProjection](#module_Projection.MercatorProjection)</td>
        <td>Provides a mercator projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/mollweide.png" width="200px"/></td>
        <td>[MollweideProjection](#module_Projection.MollweideProjection)</td>
        <td>Provides a mollweide projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/platecarré.png" width="200px"/></td>
        <td>[PlateProjection](#module_Projection.PlateProjection)</td>
        <td>Provides a plate carrée projection</td>
    </tr>
</table>

The projection is automatically instantiated by the [ProjectedCrs](#module_Crs.ProjectedCrs) class.

**Implements**: [<code>Projection</code>](#Projection)  

* [Projection](#module_Projection)
    * [.AitoffProjection](#module_Projection.AitoffProjection) ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
        * [new AitoffProjection([options])](#new_module_Projection.AitoffProjection_new)
        * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
        * [.getGeoBound()](#AbstractProjection+getGeoBound)
        * *[.unProject()](#AbstractProjection+unProject)*
        * *[.project()](#AbstractProjection+project)*
    * [.AugustProjection](#module_Projection.AugustProjection) ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
        * [new AugustProjection([options])](#new_module_Projection.AugustProjection_new)
        * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
        * [.getGeoBound()](#AbstractProjection+getGeoBound)
        * *[.unProject()](#AbstractProjection+unProject)*
        * *[.project()](#AbstractProjection+project)*
    * [.AzimuthProjection](#module_Projection.AzimuthProjection) ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
        * [new AzimuthProjection([options])](#new_module_Projection.AzimuthProjection_new)
        * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
        * [.getGeoBound()](#AbstractProjection+getGeoBound)
        * *[.unProject()](#AbstractProjection+unProject)*
        * *[.project()](#AbstractProjection+project)*
    * [.MercatorProjection](#module_Projection.MercatorProjection) ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
        * [new MercatorProjection([options])](#new_module_Projection.MercatorProjection_new)
        * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
        * [.getGeoBound()](#AbstractProjection+getGeoBound)
        * *[.unProject()](#AbstractProjection+unProject)*
        * *[.project()](#AbstractProjection+project)*
    * [.MollweideProjection](#module_Projection.MollweideProjection) ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
        * [new MollweideProjection([options])](#new_module_Projection.MollweideProjection_new)
        * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
        * [.getGeoBound()](#AbstractProjection+getGeoBound)
        * *[.unProject()](#AbstractProjection+unProject)*
        * *[.project()](#AbstractProjection+project)*
    * [.PlateProjection](#module_Projection.PlateProjection) ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
        * [new PlateProjection([options])](#new_module_Projection.PlateProjection_new)
        * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
        * [.getGeoBound()](#AbstractProjection+getGeoBound)
        * *[.unProject()](#AbstractProjection+unProject)*
        * *[.project()](#AbstractProjection+project)*
    * [.ProjectionFactory](#module_Projection.ProjectionFactory)
        * [.create(options)](#module_Projection.ProjectionFactory.create) ⇒ [<code>Projection</code>](#Projection)

<a name="module_Projection.AitoffProjection"></a>

### Projection.AitoffProjection ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
The Aitoff coordinate system is a coordinate reference system. It is composed of :
<ul>
 <li>a reference frame : the reference geoid, which is set as parameter of the options object,</li>
 <li>a projection : the Aitoff projection.</li>
</ul>

The Aitoff projection is a modified azimuthal map projection first proposed by David A. Aitoff in 1889.
Based on the equatorial form of the azimuthal equidistant projection, Aitoff halved longitudes from the central
meridian, projected by the azimuthal equidistant, and then stretched the result horizontally into a 2:1 ellipse.
<img src="../doc/images/aitoff.png" width="200px"/>

**Kind**: static class of [<code>Projection</code>](#module_Projection)  
**Extends**: [<code>AbstractProjection</code>](#AbstractProjection)  
**See**: [https://en.wikipedia.org/wiki/Aitoff_projection](https://en.wikipedia.org/wiki/Aitoff_projection)  

* [.AitoffProjection](#module_Projection.AitoffProjection) ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
    * [new AitoffProjection([options])](#new_module_Projection.AitoffProjection_new)
    * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
    * [.getGeoBound()](#AbstractProjection+getGeoBound)
    * *[.unProject()](#AbstractProjection+unProject)*
    * *[.project()](#AbstractProjection+project)*

<a name="new_module_Projection.AitoffProjection_new"></a>

#### new AitoffProjection([options])

| Param | Type | Description |
| --- | --- | --- |
| [options] | [<code>configuration</code>](#AbstractProjection.configuration) | Aitoff projection configuration. |

<a name="AbstractProjection+getProjectionCenter"></a>

#### aitoffProjection.getProjectionCenter()
**Kind**: instance method of [<code>AitoffProjection</code>](#module_Projection.AitoffProjection)  
**Implements**: [<code>getProjectionCenter</code>](#Projection+getProjectionCenter)  
<a name="AbstractProjection+getGeoBound"></a>

#### aitoffProjection.getGeoBound()
**Kind**: instance method of [<code>AitoffProjection</code>](#module_Projection.AitoffProjection)  
**Implements**: [<code>getGeoBound</code>](#Projection+getGeoBound)  
<a name="AbstractProjection+unProject"></a>

#### *aitoffProjection.unProject()*
**Kind**: instance abstract method of [<code>AitoffProjection</code>](#module_Projection.AitoffProjection)  
**Implements**: [<code>unProject</code>](#Projection+unProject)  
<a name="AbstractProjection+project"></a>

#### *aitoffProjection.project()*
**Kind**: instance abstract method of [<code>AitoffProjection</code>](#module_Projection.AitoffProjection)  
**Implements**: [<code>project</code>](#Projection+project)  
<a name="module_Projection.AugustProjection"></a>

### Projection.AugustProjection ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
The August coordinate system is a coordinate reference system. It is composed of :
<ul>
<li>a reference frame : the reference geoid, which is set as parameter of the options object,</li>
<li>a projection : the August projection.</li>
</ul>
<img src="../doc/images/august.png" width="200px">

**Kind**: static class of [<code>Projection</code>](#module_Projection)  
**Extends**: [<code>AbstractProjection</code>](#AbstractProjection)  

* [.AugustProjection](#module_Projection.AugustProjection) ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
    * [new AugustProjection([options])](#new_module_Projection.AugustProjection_new)
    * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
    * [.getGeoBound()](#AbstractProjection+getGeoBound)
    * *[.unProject()](#AbstractProjection+unProject)*
    * *[.project()](#AbstractProjection+project)*

<a name="new_module_Projection.AugustProjection_new"></a>

#### new AugustProjection([options])

| Param | Type | Description |
| --- | --- | --- |
| [options] | [<code>configuration</code>](#AbstractProjection.configuration) | August projection configuration. |

<a name="AbstractProjection+getProjectionCenter"></a>

#### augustProjection.getProjectionCenter()
**Kind**: instance method of [<code>AugustProjection</code>](#module_Projection.AugustProjection)  
**Implements**: [<code>getProjectionCenter</code>](#Projection+getProjectionCenter)  
<a name="AbstractProjection+getGeoBound"></a>

#### augustProjection.getGeoBound()
**Kind**: instance method of [<code>AugustProjection</code>](#module_Projection.AugustProjection)  
**Implements**: [<code>getGeoBound</code>](#Projection+getGeoBound)  
<a name="AbstractProjection+unProject"></a>

#### *augustProjection.unProject()*
**Kind**: instance abstract method of [<code>AugustProjection</code>](#module_Projection.AugustProjection)  
**Implements**: [<code>unProject</code>](#Projection+unProject)  
<a name="AbstractProjection+project"></a>

#### *augustProjection.project()*
**Kind**: instance abstract method of [<code>AugustProjection</code>](#module_Projection.AugustProjection)  
**Implements**: [<code>project</code>](#Projection+project)  
<a name="module_Projection.AzimuthProjection"></a>

### Projection.AzimuthProjection ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
The Azimuth coordinate system is a coordinate reference system. It is composed of :
<ul>
<li>a reference frame : the reference geoid, which is set as parameter of the options object,</li>
<li>a projection : the Azimuth projection.</li>
</ul>
<img src="../doc/images/azimuth.png" width="200px"/>

**Kind**: static class of [<code>Projection</code>](#module_Projection)  
**Extends**: [<code>AbstractProjection</code>](#AbstractProjection)  
**See**: [https://en.wikipedia.org/wiki/Azimuthal_equidistant_projection](https://en.wikipedia.org/wiki/Azimuthal_equidistant_projection)  

* [.AzimuthProjection](#module_Projection.AzimuthProjection) ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
    * [new AzimuthProjection([options])](#new_module_Projection.AzimuthProjection_new)
    * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
    * [.getGeoBound()](#AbstractProjection+getGeoBound)
    * *[.unProject()](#AbstractProjection+unProject)*
    * *[.project()](#AbstractProjection+project)*

<a name="new_module_Projection.AzimuthProjection_new"></a>

#### new AzimuthProjection([options])

| Param | Type | Description |
| --- | --- | --- |
| [options] | [<code>azimuth_configuration</code>](#AbstractProjection.azimuth_configuration) | Azimuthal projection configuration. |

<a name="AbstractProjection+getProjectionCenter"></a>

#### azimuthProjection.getProjectionCenter()
**Kind**: instance method of [<code>AzimuthProjection</code>](#module_Projection.AzimuthProjection)  
**Implements**: [<code>getProjectionCenter</code>](#Projection+getProjectionCenter)  
<a name="AbstractProjection+getGeoBound"></a>

#### azimuthProjection.getGeoBound()
**Kind**: instance method of [<code>AzimuthProjection</code>](#module_Projection.AzimuthProjection)  
**Implements**: [<code>getGeoBound</code>](#Projection+getGeoBound)  
<a name="AbstractProjection+unProject"></a>

#### *azimuthProjection.unProject()*
**Kind**: instance abstract method of [<code>AzimuthProjection</code>](#module_Projection.AzimuthProjection)  
**Implements**: [<code>unProject</code>](#Projection+unProject)  
<a name="AbstractProjection+project"></a>

#### *azimuthProjection.project()*
**Kind**: instance abstract method of [<code>AzimuthProjection</code>](#module_Projection.AzimuthProjection)  
**Implements**: [<code>project</code>](#Projection+project)  
<a name="module_Projection.MercatorProjection"></a>

### Projection.MercatorProjection ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
The Mercator coordinate system is a coordinate reference system. It is composed of :
<ul>
<li>a reference frame : the reference geoide, which is set as parameter of the options object,</li>
<li>a projection : the Mercator projection.</li>
</ul>
The Mercator projection is a cylindrical map projection presented by the Flemish geographer and cartographer
Gerardus Mercator in 1569. It became the standard map projection for nautical purposes because of its ability to
represent lines of constant course<br/>
<img src="../doc/images/mercator.png" width="200px"/>

**Kind**: static class of [<code>Projection</code>](#module_Projection)  
**Extends**: [<code>AbstractProjection</code>](#AbstractProjection)  
**See**: [https://en.wikipedia.org/wiki/Mercator_projection](https://en.wikipedia.org/wiki/Mercator_projection)  

* [.MercatorProjection](#module_Projection.MercatorProjection) ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
    * [new MercatorProjection([options])](#new_module_Projection.MercatorProjection_new)
    * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
    * [.getGeoBound()](#AbstractProjection+getGeoBound)
    * *[.unProject()](#AbstractProjection+unProject)*
    * *[.project()](#AbstractProjection+project)*

<a name="new_module_Projection.MercatorProjection_new"></a>

#### new MercatorProjection([options])

| Param | Type | Description |
| --- | --- | --- |
| [options] | [<code>mercator_configuration</code>](#AbstractProjection.mercator_configuration) | Mercator projection configuration. |

<a name="AbstractProjection+getProjectionCenter"></a>

#### mercatorProjection.getProjectionCenter()
**Kind**: instance method of [<code>MercatorProjection</code>](#module_Projection.MercatorProjection)  
**Implements**: [<code>getProjectionCenter</code>](#Projection+getProjectionCenter)  
<a name="AbstractProjection+getGeoBound"></a>

#### mercatorProjection.getGeoBound()
**Kind**: instance method of [<code>MercatorProjection</code>](#module_Projection.MercatorProjection)  
**Implements**: [<code>getGeoBound</code>](#Projection+getGeoBound)  
<a name="AbstractProjection+unProject"></a>

#### *mercatorProjection.unProject()*
**Kind**: instance abstract method of [<code>MercatorProjection</code>](#module_Projection.MercatorProjection)  
**Implements**: [<code>unProject</code>](#Projection+unProject)  
<a name="AbstractProjection+project"></a>

#### *mercatorProjection.project()*
**Kind**: instance abstract method of [<code>MercatorProjection</code>](#module_Projection.MercatorProjection)  
**Implements**: [<code>project</code>](#Projection+project)  
<a name="module_Projection.MollweideProjection"></a>

### Projection.MollweideProjection ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
The Mollweide coordinate system is a coordinate reference system. It is composed of :
<ul>
<li>a reference frame : the reference geoid, which is set as parameter of the options object,</li>
<li>a projection : the Mollweide projection.</li>
</ul>
The Mollweide projection is an equal-area, pseudocylindrical map projection generally used for global maps of
the world or night sky.<br/>
<img src="../doc/images/mollweide.png" width="200px"/>

**Kind**: static class of [<code>Projection</code>](#module_Projection)  
**Extends**: [<code>AbstractProjection</code>](#AbstractProjection)  
**See**: [https://en.wikipedia.org/wiki/Mollweide_projection](https://en.wikipedia.org/wiki/Mollweide_projection)  

* [.MollweideProjection](#module_Projection.MollweideProjection) ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
    * [new MollweideProjection([options])](#new_module_Projection.MollweideProjection_new)
    * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
    * [.getGeoBound()](#AbstractProjection+getGeoBound)
    * *[.unProject()](#AbstractProjection+unProject)*
    * *[.project()](#AbstractProjection+project)*

<a name="new_module_Projection.MollweideProjection_new"></a>

#### new MollweideProjection([options])

| Param | Type | Description |
| --- | --- | --- |
| [options] | [<code>configuration</code>](#AbstractProjection.configuration) | No options. |

<a name="AbstractProjection+getProjectionCenter"></a>

#### mollweideProjection.getProjectionCenter()
**Kind**: instance method of [<code>MollweideProjection</code>](#module_Projection.MollweideProjection)  
**Implements**: [<code>getProjectionCenter</code>](#Projection+getProjectionCenter)  
<a name="AbstractProjection+getGeoBound"></a>

#### mollweideProjection.getGeoBound()
**Kind**: instance method of [<code>MollweideProjection</code>](#module_Projection.MollweideProjection)  
**Implements**: [<code>getGeoBound</code>](#Projection+getGeoBound)  
<a name="AbstractProjection+unProject"></a>

#### *mollweideProjection.unProject()*
**Kind**: instance abstract method of [<code>MollweideProjection</code>](#module_Projection.MollweideProjection)  
**Implements**: [<code>unProject</code>](#Projection+unProject)  
<a name="AbstractProjection+project"></a>

#### *mollweideProjection.project()*
**Kind**: instance abstract method of [<code>MollweideProjection</code>](#module_Projection.MollweideProjection)  
**Implements**: [<code>project</code>](#Projection+project)  
<a name="module_Projection.PlateProjection"></a>

### Projection.PlateProjection ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
The Plate coordinate system is a coordinate reference system. It is composed of :
<ul>
<li>a reference frame : the reference geoid, which is set as parameter of the options object,</li>
<li>a projection : the Plate carrée projection.</li>
</ul>
<img src="../doc/images/platecarré.png" width="200px"/>

**Kind**: static class of [<code>Projection</code>](#module_Projection)  
**Extends**: [<code>AbstractProjection</code>](#AbstractProjection)  
**See**: [https://en.wikipedia.org/wiki/Mollweide_projection](https://en.wikipedia.org/wiki/Mollweide_projection)  

* [.PlateProjection](#module_Projection.PlateProjection) ⇐ [<code>AbstractProjection</code>](#AbstractProjection)
    * [new PlateProjection([options])](#new_module_Projection.PlateProjection_new)
    * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
    * [.getGeoBound()](#AbstractProjection+getGeoBound)
    * *[.unProject()](#AbstractProjection+unProject)*
    * *[.project()](#AbstractProjection+project)*

<a name="new_module_Projection.PlateProjection_new"></a>

#### new PlateProjection([options])

| Param | Type | Description |
| --- | --- | --- |
| [options] | [<code>configuration</code>](#AbstractProjection.configuration) | No options. |

<a name="AbstractProjection+getProjectionCenter"></a>

#### plateProjection.getProjectionCenter()
**Kind**: instance method of [<code>PlateProjection</code>](#module_Projection.PlateProjection)  
**Implements**: [<code>getProjectionCenter</code>](#Projection+getProjectionCenter)  
<a name="AbstractProjection+getGeoBound"></a>

#### plateProjection.getGeoBound()
**Kind**: instance method of [<code>PlateProjection</code>](#module_Projection.PlateProjection)  
**Implements**: [<code>getGeoBound</code>](#Projection+getGeoBound)  
<a name="AbstractProjection+unProject"></a>

#### *plateProjection.unProject()*
**Kind**: instance abstract method of [<code>PlateProjection</code>](#module_Projection.PlateProjection)  
**Implements**: [<code>unProject</code>](#Projection+unProject)  
<a name="AbstractProjection+project"></a>

#### *plateProjection.project()*
**Kind**: instance abstract method of [<code>PlateProjection</code>](#module_Projection.PlateProjection)  
**Implements**: [<code>project</code>](#Projection+project)  
<a name="module_Projection.ProjectionFactory"></a>

### Projection.ProjectionFactory
Factory to create a projection

**Kind**: static class of [<code>Projection</code>](#module_Projection)  
<a name="module_Projection.ProjectionFactory.create"></a>

#### ProjectionFactory.create(options) ⇒ [<code>Projection</code>](#Projection)
Create a projection

**Kind**: static method of [<code>ProjectionFactory</code>](#module_Projection.ProjectionFactory)  
**Throws**:

- <code>RangeError</code> Will throw when options.projectionName is not part of [PROJECTION](#PROJECTION)

**Throw**: <code>ReferenceError</code> Will throw when options.projectionName is not defined  

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>configuration</code>](#AbstractProjection.configuration) \| [<code>azimuth_configuration</code>](#AbstractProjection.azimuth_configuration) \| [<code>mercator_configuration</code>](#AbstractProjection.mercator_configuration) | Options. |

<a name="module_Provider"></a>

## Provider
Provider

**Implements**: [<code>Provider</code>](#Provider)  

* [Provider](#module_Provider)
    * [.AbstractProvider](#module_Provider.AbstractProvider)
        * [new AbstractProvider(options)](#new_module_Provider.AbstractProvider_new)
    * [.ConstellationProvider](#module_Provider.ConstellationProvider) ⇐ <code>AbstractProvider</code>
        * [new ConstellationProvider(options)](#new_module_Provider.ConstellationProvider_new)
    * [.CraterProvider](#module_Provider.CraterProvider) ⇐ <code>AbstractProvider</code>
        * [new CraterProvider(options)](#new_module_Provider.CraterProvider_new)
    * [.OpenSearchProvider](#module_Provider.OpenSearchProvider) ⇐ <code>AbstractProvider</code>
        * [new OpenSearchProvider(options)](#new_module_Provider.OpenSearchProvider_new)
    * [.PlanetProvider](#module_Provider.PlanetProvider) ⇐ <code>AbstractProvider</code>
        * [new PlanetProvider(options)](#new_module_Provider.PlanetProvider_new)
    * [.StarProvider](#module_Provider.StarProvider) ⇐ <code>AbstractProvider</code>
        * [new StarProvider(options)](#new_module_Provider.StarProvider_new)

<a name="module_Provider.AbstractProvider"></a>

### Provider.AbstractProvider
Abstract Provider constructor

**Kind**: static class of [<code>Provider</code>](#module_Provider)  
<a name="new_module_Provider.AbstractProvider_new"></a>

#### new AbstractProvider(options)

| Param | Type |
| --- | --- |
| options | <code>object</code> | 

<a name="module_Provider.ConstellationProvider"></a>

### Provider.ConstellationProvider ⇐ <code>AbstractProvider</code>
ConstellationProvider context constructor

**Kind**: static class of [<code>Provider</code>](#module_Provider)  
**Extends**: <code>AbstractProvider</code>  
<a name="new_module_Provider.ConstellationProvider_new"></a>

#### new ConstellationProvider(options)

| Param | Type |
| --- | --- |
| options | <code>object</code> | 

<a name="module_Provider.CraterProvider"></a>

### Provider.CraterProvider ⇐ <code>AbstractProvider</code>
Displays the name of the crater

**Kind**: static class of [<code>Provider</code>](#module_Provider)  
**Extends**: <code>AbstractProvider</code>  
<a name="new_module_Provider.CraterProvider_new"></a>

#### new CraterProvider(options)

| Param | Type |
| --- | --- |
| options | <code>object</code> | 

<a name="module_Provider.OpenSearchProvider"></a>

### Provider.OpenSearchProvider ⇐ <code>AbstractProvider</code>
OpenSearchProvider context constructor

**Kind**: static class of [<code>Provider</code>](#module_Provider)  
**Extends**: <code>AbstractProvider</code>  
<a name="new_module_Provider.OpenSearchProvider_new"></a>

#### new OpenSearchProvider(options)

| Param | Type |
| --- | --- |
| options | <code>object</code> | 

<a name="module_Provider.PlanetProvider"></a>

### Provider.PlanetProvider ⇐ <code>AbstractProvider</code>
Providing planet positions based on ephemeris computations

**Kind**: static class of [<code>Provider</code>](#module_Provider)  
**Extends**: <code>AbstractProvider</code>  
**See**: http://www.abecedarical.com/javascript/script_planet_orbits.html  
<a name="new_module_Provider.PlanetProvider_new"></a>

#### new PlanetProvider(options)

| Param | Type |
| --- | --- |
| options | <code>Object</code> | 

<a name="module_Provider.StarProvider"></a>

### Provider.StarProvider ⇐ <code>AbstractProvider</code>
Specific star catalogue provider of the Brightest Stars (Ochsenbein+ 1988) from VizieR database

**Kind**: static class of [<code>Provider</code>](#module_Provider)  
**Extends**: <code>AbstractProvider</code>  
**See**: Search Catalogue of the Brightest Stars (Ochsenbein+ 1988) in VizieR database for more details  
<a name="new_module_Provider.StarProvider_new"></a>

#### new StarProvider(options)

| Param | Type |
| --- | --- |
| options | <code>object</code> | 

<a name="module_ReverseNameResolver"></a>

## ReverseNameResolver
Reverse Name resolver module : API allowing to retrieve information from a geo picking

**Implements**: [<code>ReverseNameResolver</code>](#ReverseNameResolver)  

* [ReverseNameResolver](#module_ReverseNameResolver)
    * [.CDSReverseNameResolver](#module_ReverseNameResolver.CDSReverseNameResolver) ⇐ <code>AbstractReverseNameResolver</code>
        * [new CDSReverseNameResolver(options)](#new_module_ReverseNameResolver.CDSReverseNameResolver_new)
        * *[.handle()](#AbstractReverseNameResolver+handle)*
        * *[.remove()](#AbstractReverseNameResolver+remove)*
    * [.DefaultReverseNameResolver](#module_ReverseNameResolver.DefaultReverseNameResolver) ⇐ <code>AbstractReverseNameResolver</code>
        * [new DefaultReverseNameResolver(options)](#new_module_ReverseNameResolver.DefaultReverseNameResolver_new)
        * *[.handle()](#AbstractReverseNameResolver+handle)*
        * *[.remove()](#AbstractReverseNameResolver+remove)*

<a name="module_ReverseNameResolver.CDSReverseNameResolver"></a>

### ReverseNameResolver.CDSReverseNameResolver ⇐ <code>AbstractReverseNameResolver</code>
Plugin to access to CDS reverse name resolver

**Kind**: static class of [<code>ReverseNameResolver</code>](#module_ReverseNameResolver)  
**Extends**: <code>AbstractReverseNameResolver</code>  

* [.CDSReverseNameResolver](#module_ReverseNameResolver.CDSReverseNameResolver) ⇐ <code>AbstractReverseNameResolver</code>
    * [new CDSReverseNameResolver(options)](#new_module_ReverseNameResolver.CDSReverseNameResolver_new)
    * *[.handle()](#AbstractReverseNameResolver+handle)*
    * *[.remove()](#AbstractReverseNameResolver+remove)*

<a name="new_module_ReverseNameResolver.CDSReverseNameResolver_new"></a>

#### new CDSReverseNameResolver(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>Context</code>](#Context) | Context |

<a name="AbstractReverseNameResolver+handle"></a>

#### *cdsReverseNameResolver.handle()*
**Kind**: instance abstract method of [<code>CDSReverseNameResolver</code>](#module_ReverseNameResolver.CDSReverseNameResolver)  
<a name="AbstractReverseNameResolver+remove"></a>

#### *cdsReverseNameResolver.remove()*
**Kind**: instance abstract method of [<code>CDSReverseNameResolver</code>](#module_ReverseNameResolver.CDSReverseNameResolver)  
<a name="module_ReverseNameResolver.DefaultReverseNameResolver"></a>

### ReverseNameResolver.DefaultReverseNameResolver ⇐ <code>AbstractReverseNameResolver</code>
Plugin to access to Default reverse name resolver

**Kind**: static class of [<code>ReverseNameResolver</code>](#module_ReverseNameResolver)  
**Extends**: <code>AbstractReverseNameResolver</code>  

* [.DefaultReverseNameResolver](#module_ReverseNameResolver.DefaultReverseNameResolver) ⇐ <code>AbstractReverseNameResolver</code>
    * [new DefaultReverseNameResolver(options)](#new_module_ReverseNameResolver.DefaultReverseNameResolver_new)
    * *[.handle()](#AbstractReverseNameResolver+handle)*
    * *[.remove()](#AbstractReverseNameResolver+remove)*

<a name="new_module_ReverseNameResolver.DefaultReverseNameResolver_new"></a>

#### new DefaultReverseNameResolver(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>Context</code>](#Context) | Context |

<a name="AbstractReverseNameResolver+handle"></a>

#### *defaultReverseNameResolver.handle()*
**Kind**: instance abstract method of [<code>DefaultReverseNameResolver</code>](#module_ReverseNameResolver.DefaultReverseNameResolver)  
<a name="AbstractReverseNameResolver+remove"></a>

#### *defaultReverseNameResolver.remove()*
**Kind**: instance abstract method of [<code>DefaultReverseNameResolver</code>](#module_ReverseNameResolver.DefaultReverseNameResolver)  
<a name="module_NameResolver"></a>

## NameResolver
Name resolver module : API allowing to search object name and zoom to it

**Implements**: [<code>NameResolver</code>](#NameResolver)  

* [NameResolver](#module_NameResolver)
    * [.CDSNameResolver](#module_NameResolver.CDSNameResolver) ⇐ <code>AbstractNameResolver</code>
        * [new CDSNameResolver(options)](#new_module_NameResolver.CDSNameResolver_new)
        * *[.handle()](#AbstractNameResolver+handle)*
        * *[.remove()](#AbstractNameResolver+remove)*
    * [.DefaultNameResolver](#module_NameResolver.DefaultNameResolver) ⇐ <code>AbstractNameResolver</code>
        * [new DefaultNameResolver(options)](#new_module_NameResolver.DefaultNameResolver_new)
        * *[.handle()](#AbstractNameResolver+handle)*
        * *[.remove()](#AbstractNameResolver+remove)*
    * [.DictionaryNameResolver](#module_NameResolver.DictionaryNameResolver) ⇐ <code>AbstractNameResolver</code>
        * [new DictionaryNameResolver(options)](#new_module_NameResolver.DictionaryNameResolver_new)
        * *[.handle()](#AbstractNameResolver+handle)*
        * *[.remove()](#AbstractNameResolver+remove)*
    * [.IMCCENameResolver](#module_NameResolver.IMCCENameResolver) ⇐ <code>AbstractNameResolver</code>
        * [new IMCCENameResolver(options)](#new_module_NameResolver.IMCCENameResolver_new)
        * *[.handle()](#AbstractNameResolver+handle)*
        * *[.remove()](#AbstractNameResolver+remove)*
    * [.NameResolver](#module_NameResolver.NameResolver)
        * [.goTo](#module_NameResolver.NameResolver.goTo)
        * [.zoomTo](#module_NameResolver.NameResolver.zoomTo)
        * [.init(m)](#module_NameResolver.NameResolver.init)
        * [.remove()](#module_NameResolver.NameResolver.remove)
        * [.setContext()](#module_NameResolver.NameResolver.setContext)

<a name="module_NameResolver.CDSNameResolver"></a>

### NameResolver.CDSNameResolver ⇐ <code>AbstractNameResolver</code>
Plugin to access to CDS name resolver

**Kind**: static class of [<code>NameResolver</code>](#module_NameResolver)  
**Extends**: <code>AbstractNameResolver</code>  

* [.CDSNameResolver](#module_NameResolver.CDSNameResolver) ⇐ <code>AbstractNameResolver</code>
    * [new CDSNameResolver(options)](#new_module_NameResolver.CDSNameResolver_new)
    * *[.handle()](#AbstractNameResolver+handle)*
    * *[.remove()](#AbstractNameResolver+remove)*

<a name="new_module_NameResolver.CDSNameResolver_new"></a>

#### new CDSNameResolver(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>Context</code>](#Context) | Context |

<a name="AbstractNameResolver+handle"></a>

#### *cdsNameResolver.handle()*
**Kind**: instance abstract method of [<code>CDSNameResolver</code>](#module_NameResolver.CDSNameResolver)  
<a name="AbstractNameResolver+remove"></a>

#### *cdsNameResolver.remove()*
**Kind**: instance abstract method of [<code>CDSNameResolver</code>](#module_NameResolver.CDSNameResolver)  
<a name="module_NameResolver.DefaultNameResolver"></a>

### NameResolver.DefaultNameResolver ⇐ <code>AbstractNameResolver</code>
Plugin to access to default name resolver

**Kind**: static class of [<code>NameResolver</code>](#module_NameResolver)  
**Extends**: <code>AbstractNameResolver</code>  

* [.DefaultNameResolver](#module_NameResolver.DefaultNameResolver) ⇐ <code>AbstractNameResolver</code>
    * [new DefaultNameResolver(options)](#new_module_NameResolver.DefaultNameResolver_new)
    * *[.handle()](#AbstractNameResolver+handle)*
    * *[.remove()](#AbstractNameResolver+remove)*

<a name="new_module_NameResolver.DefaultNameResolver_new"></a>

#### new DefaultNameResolver(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>Context</code>](#Context) | Context |

<a name="AbstractNameResolver+handle"></a>

#### *defaultNameResolver.handle()*
**Kind**: instance abstract method of [<code>DefaultNameResolver</code>](#module_NameResolver.DefaultNameResolver)  
<a name="AbstractNameResolver+remove"></a>

#### *defaultNameResolver.remove()*
**Kind**: instance abstract method of [<code>DefaultNameResolver</code>](#module_NameResolver.DefaultNameResolver)  
<a name="module_NameResolver.DictionaryNameResolver"></a>

### NameResolver.DictionaryNameResolver ⇐ <code>AbstractNameResolver</code>
Plugin to access to the dictionary name resolver

**Kind**: static class of [<code>NameResolver</code>](#module_NameResolver)  
**Extends**: <code>AbstractNameResolver</code>  

* [.DictionaryNameResolver](#module_NameResolver.DictionaryNameResolver) ⇐ <code>AbstractNameResolver</code>
    * [new DictionaryNameResolver(options)](#new_module_NameResolver.DictionaryNameResolver_new)
    * *[.handle()](#AbstractNameResolver+handle)*
    * *[.remove()](#AbstractNameResolver+remove)*

<a name="new_module_NameResolver.DictionaryNameResolver_new"></a>

#### new DictionaryNameResolver(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>Context</code>](#Context) | Configuration properties |

<a name="AbstractNameResolver+handle"></a>

#### *dictionaryNameResolver.handle()*
**Kind**: instance abstract method of [<code>DictionaryNameResolver</code>](#module_NameResolver.DictionaryNameResolver)  
<a name="AbstractNameResolver+remove"></a>

#### *dictionaryNameResolver.remove()*
**Kind**: instance abstract method of [<code>DictionaryNameResolver</code>](#module_NameResolver.DictionaryNameResolver)  
<a name="module_NameResolver.IMCCENameResolver"></a>

### NameResolver.IMCCENameResolver ⇐ <code>AbstractNameResolver</code>
Plugin to access to IMCCE name resolver

**Kind**: static class of [<code>NameResolver</code>](#module_NameResolver)  
**Extends**: <code>AbstractNameResolver</code>  

* [.IMCCENameResolver](#module_NameResolver.IMCCENameResolver) ⇐ <code>AbstractNameResolver</code>
    * [new IMCCENameResolver(options)](#new_module_NameResolver.IMCCENameResolver_new)
    * *[.handle()](#AbstractNameResolver+handle)*
    * *[.remove()](#AbstractNameResolver+remove)*

<a name="new_module_NameResolver.IMCCENameResolver_new"></a>

#### new IMCCENameResolver(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>Context</code>](#Context) | Context |

<a name="AbstractNameResolver+handle"></a>

#### *imcceNameResolver.handle()*
**Kind**: instance abstract method of [<code>IMCCENameResolver</code>](#module_NameResolver.IMCCENameResolver)  
<a name="AbstractNameResolver+remove"></a>

#### *imcceNameResolver.remove()*
**Kind**: instance abstract method of [<code>IMCCENameResolver</code>](#module_NameResolver.IMCCENameResolver)  
<a name="module_NameResolver.NameResolver"></a>

### NameResolver.NameResolver
Name resolver

**Kind**: static class of [<code>NameResolver</code>](#module_NameResolver)  

* [.NameResolver](#module_NameResolver.NameResolver)
    * [.goTo](#module_NameResolver.NameResolver.goTo)
    * [.zoomTo](#module_NameResolver.NameResolver.zoomTo)
    * [.init(m)](#module_NameResolver.NameResolver.init)
    * [.remove()](#module_NameResolver.NameResolver.remove)
    * [.setContext()](#module_NameResolver.NameResolver.setContext)

<a name="module_NameResolver.NameResolver.goTo"></a>

#### NameResolver.goTo
Search for object name
   Object name could be:
   <ul>
       <li>Degree in "HMS DMS" or "deg deg"</li>
       <li>Object name as "Mars", "m31", "Mizar"</li>
       <li>For debug : healpix(order,pixelIndex)</li>
   </ul>

**Kind**: static property of [<code>NameResolver</code>](#module_NameResolver.NameResolver)  
**Emits**: <code>Mizar#plugin:not_found</code>  
<a name="module_NameResolver.NameResolver.zoomTo"></a>

#### NameResolver.zoomTo
Zoom to the given longitude/latitude and add target at the end

**Kind**: static property of [<code>NameResolver</code>](#module_NameResolver.NameResolver)  

| Param | Description |
| --- | --- |
| lon | Longitude |
| lat | Latitude |
| crs | coordinate reference system of the (longitude, latitude) |
| callback | Callback once animation is over |
| args | Callback arguments |

<a name="module_NameResolver.NameResolver.init"></a>

#### NameResolver.init(m)
Init name resolver

**Kind**: static method of [<code>NameResolver</code>](#module_NameResolver.NameResolver)  

| Param | Type | Description |
| --- | --- | --- |
| m | [<code>Mizar</code>](#Mizar) | Mizar API |

<a name="module_NameResolver.NameResolver.remove"></a>

#### NameResolver.remove()
Unregisters all event handlers

**Kind**: static method of [<code>NameResolver</code>](#module_NameResolver.NameResolver)  
<a name="module_NameResolver.NameResolver.setContext"></a>

#### NameResolver.setContext()
Set context

**Kind**: static method of [<code>NameResolver</code>](#module_NameResolver.NameResolver)  
<a name="Animation"></a>

## Animation
Animation is an interface to handle animations through a [Globe](#Globe).<br/>
Mizar is able to create different types of animation on a globe :
<ul>
    <li>[InertiaAnimation](#module_Animation.InertiaAnimation) : Animation simulating inertia for camera navigation</li>
    <li>[InterpolatedAnimation](#module_Animation.InterpolatedAnimation) : Generic animation to interpolate arbitrary values</li>
    <li>[PathAnimation](#module_Animation.PathAnimation) : Animation defined with a path</li>
    <li>[SegmentedAnimation](#module_Animation.SegmentedAnimation) : Animation defined with segments</li>
</ul>

**Kind**: global interface  
**See**: [the animation package](#module_Animation)  

* [Animation](#Animation)
    * [.getRenderContext()](#Animation+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext) \| <code>null</code>
    * [.getStatus()](#Animation+getStatus) ⇒ [<code>ANIMATION_STATUS</code>](#ANIMATION_STATUS)
    * [.start()](#Animation+start)
    * [.pause()](#Animation+pause)
    * [.stop()](#Animation+stop)

<a name="Animation+getRenderContext"></a>

### animation.getRenderContext() ⇒ [<code>RenderContext</code>](#RenderContext) \| <code>null</code>
Returns the rendering context.

**Kind**: instance method of [<code>Animation</code>](#Animation)  
**Returns**: [<code>RenderContext</code>](#RenderContext) \| <code>null</code> - the rendering context  
<a name="Animation+getStatus"></a>

### animation.getStatus() ⇒ [<code>ANIMATION_STATUS</code>](#ANIMATION_STATUS)
Returns the status of the animation.

**Kind**: instance method of [<code>Animation</code>](#Animation)  
<a name="Animation+start"></a>

### animation.start()
Starts the animation, records the start time in startTime member
and registers the animation.

**Kind**: instance method of [<code>Animation</code>](#Animation)  
<a name="Animation+pause"></a>

### animation.pause()
Pauses the animation.

**Kind**: instance method of [<code>Animation</code>](#Animation)  
<a name="Animation+stop"></a>

### animation.stop()
Stops the animation and unregisters the animation.#

**Kind**: instance method of [<code>Animation</code>](#Animation)  
<a name="Context"></a>

## Context
Context is an interface to handle a context, which allows [Mizar](#Mizar)  :
<ul>
    <li>to handle a [Globe](#Globe)</li>
    <li>to handle a [coordinate reference system](#Crs)</li>
    <li>to handle a [Animation](#Animation)</li>
    <li>to handle the graphical components</li>
</ul>
Mizar owns different contexts:
<table border="1">
    <tr>
        <td><img src="../doc/images/nav_astro.png" width="200px"/></td>
        <td>[SkyContext](#module_Context.SkyContext)</td>
        <td>A context representing a sky</td>
    </tr>
    <tr>
        <td><img src="../doc/images/nav_planet.png" width="200px"/></td>
        <td>[PlanetContext](#module_Context.PlanetContext)</td>
        <td>A context representing a planet</td>
    </tr>
</table>
In addition to the two contexts, the client can define two sub-contexts :
<ul>
    <li>The planet without backgound</li>
    <li>The planet with the sky background</li>
</ul>

In addition to the classes, a [factory](#module_Context.ContextFactory) is available to help for creating
context. Once the context is created, the client can handle it by the use of its [interface](#Context).

**Kind**: global interface  
**See**: [the context package](#module_Context)  

* [Context](#Context)
    * [.getContextConfiguration()](#Context+getContextConfiguration) ⇒ <code>Object</code>
    * [.getMizarConfiguration()](#Context+getMizarConfiguration) ⇒ <code>Object</code>
    * [.getPositionTracker()](#Context+getPositionTracker) ⇒ [<code>PositionTracker</code>](#PositionTracker)
    * [.getElevationTracker()](#Context+getElevationTracker) ⇒ [<code>ElevationTracker</code>](#ElevationTracker)
    * [.setCompassVisible(divName, visible)](#Context+setCompassVisible)
    * [.setComponentVisibility(componentId, isVisible)](#Context+setComponentVisibility)
    * [.showComponents()](#Context+showComponents)
    * [.show()](#Context+show)
    * [.hideComponents(uiArray)](#Context+hideComponents)
    * [.hide()](#Context+hide)
    * [.showAdditionalLayers()](#Context+showAdditionalLayers)
    * [.hideAdditionalLayers()](#Context+hideAdditionalLayers)
    * [.getLonLatFromPixel(x, y)](#Context+getLonLatFromPixel) ⇒ <code>Array.&lt;float&gt;</code>
    * [.getPixelFromLonLat(longitude, latitude)](#Context+getPixelFromLonLat) ⇒ <code>Array.&lt;int&gt;</code>
    * [.getElevation(lon, lat)](#Context+getElevation) ⇒ <code>float</code>
    * [.getLayers()](#Context+getLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
    * [.getLayerByID(layerId)](#Context+getLayerByID) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
    * [.getLayerByName(layerName)](#Context+getLayerByName) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
    * [.setBackgroundLayer(survey)](#Context+setBackgroundLayer) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
    * [.setBackgroundLayerByID(surveyID)](#Context+setBackgroundLayerByID) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
    * [.getAdditionalLayers()](#Context+getAdditionalLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
    * [.addLayer(mizarDescription)](#Context+addLayer) ⇒ [<code>Layer</code>](#Layer)
    * [.removeLayer(layerID)](#Context+removeLayer) ⇒ [<code>Layer</code>](#Layer)
    * [.removeAllLayers()](#Context+removeAllLayers)
    * [.addDraw(layer)](#Context+addDraw)
    * [.removeDraw(layer)](#Context+removeDraw)
    * [.getRenderContext()](#Context+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
    * [.getMode()](#Context+getMode) ⇒ [<code>CONTEXT</code>](#CONTEXT)
    * [.setCoordinateSystem(cs)](#Context+setCoordinateSystem)
    * [.getCoordinateSystem()](#Context+getCoordinateSystem) ⇒ [<code>Crs</code>](#Crs)
    * [.getNavigation()](#Context+getNavigation) ⇒ [<code>Navigation</code>](#Navigation)
    * [.addAnimation(anim)](#Context+addAnimation)
    * [.removeAnimation(anim)](#Context+removeAnimation)
    * [.getTileManager()](#Context+getTileManager) ⇒ <code>TileManager</code>
    * [.dispose()](#Context+dispose)
    * [.refresh()](#Context+refresh)
    * [.destroy()](#Context+destroy)
    * [.disable()](#Context+disable)
    * [.enable()](#Context+enable)
    * ["modifiedNavigation"](#Context+event_modifiedNavigation)
    * ["startNavigation"](#Context+event_startNavigation)
    * ["endNavigation"](#Context+event_endNavigation)
    * ["startLoad"](#Context+event_startLoad)
    * ["endLoad"](#Context+event_endLoad)
    * ["backgroundLayer"](#Context+event_backgroundLayer)
    * ["backgroundSurveyError"](#Context+event_backgroundSurveyError)
    * ["baseLayersError"](#Context+event_baseLayersError)
    * ["baseLayersReady"](#Context+event_baseLayersReady)
    * ["startBackgroundLoad"](#Context+event_startBackgroundLoad)
    * ["endBackgroundLoad"](#Context+event_endBackgroundLoad)
    * ["features:added"](#Context+features_added)
    * ["layer:add"](#Context+layer_add)
    * ["layer:remove"](#Context+layer_remove)
    * ["modifiedCrs"](#Context+event_modifiedCrs)

<a name="Context+getContextConfiguration"></a>

### context.getContextConfiguration() ⇒ <code>Object</code>
Returns the context Configuration

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: <code>Object</code> - - see options.skyContext or options.planetContext for [{Mizar]({Mizar)}  
<a name="Context+getMizarConfiguration"></a>

### context.getMizarConfiguration() ⇒ <code>Object</code>
Returns the mizar Configuration

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: <code>Object</code> - - see options.configuration for [{Mizar]({Mizar)}  
<a name="Context+getPositionTracker"></a>

### context.getPositionTracker() ⇒ [<code>PositionTracker</code>](#PositionTracker)
Returns the position tracker.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+getElevationTracker"></a>

### context.getElevationTracker() ⇒ [<code>ElevationTracker</code>](#ElevationTracker)
Returns the elevation tracker.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+setCompassVisible"></a>

### context.setCompassVisible(divName, visible)
Sets the compass to visible or not.

**Kind**: instance method of [<code>Context</code>](#Context)  

| Param | Type | Description |
| --- | --- | --- |
| divName | <code>string</code> | Name of the compass div |
| visible | <code>boolean</code> | Visible or not |

<a name="Context+setComponentVisibility"></a>

### context.setComponentVisibility(componentId, isVisible)
Sets the UI component visibility.

**Kind**: instance method of [<code>Context</code>](#Context)  

| Param | Type | Description |
| --- | --- | --- |
| componentId | <code>string</code> | Id of the component |
| isVisible | <code>boolean</code> | Sets to True when the component must be visible |

<a name="Context+showComponents"></a>

### context.showComponents()
Shows components in the current state given by this.components.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+show"></a>

### context.show()
Start Navigation and "Show" sky or planet component.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+hideComponents"></a>

### context.hideComponents(uiArray)
Hide components

**Kind**: instance method of [<code>Context</code>](#Context)  

| Param | Description |
| --- | --- |
| uiArray | Array of components,which must not be hide. |

<a name="Context+hide"></a>

### context.hide()
Stop navigation and hide sky or planet components.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+showAdditionalLayers"></a>

### context.showAdditionalLayers()
Shows the additional layers.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+hideAdditionalLayers"></a>

### context.hideAdditionalLayers()
Hides the additional layers.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+getLonLatFromPixel"></a>

### context.getLonLatFromPixel(x, y) ⇒ <code>Array.&lt;float&gt;</code>
Returns the lon-lat from a pixel.
The pixel is expressed in the canvas frame, i.e. (0,0) corresponds to the lower-left corner of the pixel

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: <code>Array.&lt;float&gt;</code> - an array of two numbers [lon,lat] or null if the pixel is not on the globe  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>int</code> | the x pixel coordinate |
| y | <code>int</code> | the y pixel coordinate |

<a name="Context+getPixelFromLonLat"></a>

### context.getPixelFromLonLat(longitude, latitude) ⇒ <code>Array.&lt;int&gt;</code>
Returns the pixel coordinates from longitude/latitude in decimal degree.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: <code>Array.&lt;int&gt;</code> - pixels coordinates in the canvas  

| Param | Type | Description |
| --- | --- | --- |
| longitude | <code>float</code> | lonitude in decimal degree in the current coordinate reference system |
| latitude | <code>float</code> | latitude in decimal degree in the current coordinate reference system |

<a name="Context+getElevation"></a>

### context.getElevation(lon, lat) ⇒ <code>float</code>
Returns the elevation at a geo position.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: <code>float</code> - the elevation in meter at the position [lon,lat]  

| Param | Type | Description |
| --- | --- | --- |
| lon | <code>float</code> | the longitude in degree |
| lat | <code>float</code> | the latitude in degree |

<a name="Context+getLayers"></a>

### context.getLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the layers of a specific context.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - an array of layers  
<a name="Context+getLayerByID"></a>

### context.getLayerByID(layerId) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
Returns the layer based on its ID.
Looks through each value in the layer list, returning the first one that matches the ID,
or undefined if no value passes the test.
The function returns as soon as it finds an acceptable element, and doesn't traverse the entire list.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: [<code>Layer</code>](#Layer) \| <code>undefined</code> - the layer  

| Param | Type | Description |
| --- | --- | --- |
| layerId | <code>string</code> | the layer identifier |

<a name="Context+getLayerByName"></a>

### context.getLayerByName(layerName) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
Returns the layer based on its name.
Looks through the list of layers and returns the first value that matches the name of the layer.
If no match is found, undefined will be returned.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: [<code>Layer</code>](#Layer) \| <code>undefined</code> - the layer  

| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Name of the layer |

<a name="Context+setBackgroundLayer"></a>

### context.setBackgroundLayer(survey) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
Sets the background survey.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: [<code>Layer</code>](#Layer) \| <code>undefined</code> - the layer which has been added to the background  
**Emits**: <code>Context#backgroundLayer:change</code>, [<code>backgroundSurveyError</code>](#Context+event_backgroundSurveyError)  

| Param | Type | Description |
| --- | --- | --- |
| survey | <code>string</code> | The name of the layer |

<a name="Context+setBackgroundLayerByID"></a>

### context.setBackgroundLayerByID(surveyID) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
Sets the background survey by layer ID.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: [<code>Layer</code>](#Layer) \| <code>undefined</code> - the layer which has been added to the background  

| Param | Type | Description |
| --- | --- | --- |
| surveyID | <code>string</code> | The name of the layer |

<a name="Context+getAdditionalLayers"></a>

### context.getAdditionalLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the additional layers.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the additional layers by opposition to the background layers  
<a name="Context+addLayer"></a>

### context.addLayer(mizarDescription) ⇒ [<code>Layer</code>](#Layer)
Registers a new layer to globe to be visualized on the globe.

When layerPlanet is defined, the layer is added to the layerPlanet otherwise the
layer is added to the globe.
According to the attributes of the layer, the layer is either added as background or
as additional layer.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: [<code>Layer</code>](#Layer) - the created layer  
**Emits**: <code>Context#backgroundLayer:add</code>, <code>Context#additionalLayer:add</code>  

| Param | Type | Description |
| --- | --- | --- |
| mizarDescription | <code>Object</code> | See the base properties [configuration](#AbstractLayer.configuration) and specific properties for specific layers |

<a name="Context+removeLayer"></a>

### context.removeLayer(layerID) ⇒ [<code>Layer</code>](#Layer)
Removes a layer based on its identifier

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: [<code>Layer</code>](#Layer) - the removed layer  

| Param | Type | Description |
| --- | --- | --- |
| layerID | <code>string</code> | the layer identifier |

<a name="Context+removeAllLayers"></a>

### context.removeAllLayers()
Removes all layers.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+addDraw"></a>

### context.addDraw(layer)
Adds a temporary draw as a layer on the globe.<br/>
A temporary draw is used to create a subLayer or a simple draw. This added layer is not searchable and does not
subscribe to "visibility:changed" by configuration

**Kind**: instance method of [<code>Context</code>](#Context)  

| Param | Type |
| --- | --- |
| layer | [<code>Layer</code>](#Layer) | 

<a name="Context+removeDraw"></a>

### context.removeDraw(layer)
Removes the temporary draw on the globe.

**Kind**: instance method of [<code>Context</code>](#Context)  

| Param | Type |
| --- | --- |
| layer | [<code>Layer</code>](#Layer) | 

<a name="Context+getRenderContext"></a>

### context.getRenderContext() ⇒ [<code>RenderContext</code>](#RenderContext)
Returns the rendering context.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: [<code>RenderContext</code>](#RenderContext) - The rendering context  
<a name="Context+getMode"></a>

### context.getMode() ⇒ [<code>CONTEXT</code>](#CONTEXT)
Returns the mode of the globe

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: [<code>CONTEXT</code>](#CONTEXT) - the mode of the globe  
<a name="Context+setCoordinateSystem"></a>

### context.setCoordinateSystem(cs)
Sets the coordinate reference system.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Throws**:

- "incompatible coordinate reference system with globe context (e.g : sky, planet)"

**Emits**: [<code>modifiedCrs</code>](#Context+event_modifiedCrs)  

| Param | Description |
| --- | --- |
| cs | the coordinate reference system |

<a name="Context+getCoordinateSystem"></a>

### context.getCoordinateSystem() ⇒ [<code>Crs</code>](#Crs)
Returns the reference coordinate system.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: [<code>Crs</code>](#Crs) - the coordinate reference system  
<a name="Context+getNavigation"></a>

### context.getNavigation() ⇒ [<code>Navigation</code>](#Navigation)
Returns the navigation.

**Kind**: instance method of [<code>Context</code>](#Context)  
**Returns**: [<code>Navigation</code>](#Navigation) - navigation  
<a name="Context+addAnimation"></a>

### context.addAnimation(anim)
Adds an animation.

**Kind**: instance method of [<code>Context</code>](#Context)  

| Param | Type | Description |
| --- | --- | --- |
| anim | [<code>Animation</code>](#Animation) | the animation to add |

<a name="Context+removeAnimation"></a>

### context.removeAnimation(anim)
Removes an animation.

**Kind**: instance method of [<code>Context</code>](#Context)  

| Param | Type | Description |
| --- | --- | --- |
| anim | [<code>Animation</code>](#Animation) | the animation to remove |

<a name="Context+getTileManager"></a>

### context.getTileManager() ⇒ <code>TileManager</code>
Returns the tile manager.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+dispose"></a>

### context.dispose()
Cleans up every reference to gl objects and unloads all tiles of the current context.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+refresh"></a>

### context.refresh()
Refreshes rendering, must be called when canvas size is modified.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+destroy"></a>

### context.destroy()
Destroys the globe of the current context.
The globe is destroyed by :
<ul>
    <li>cleaning up every reference to gl objects and unloads all tiles</li>
    <li>Removing the renderer from all the tiles</li>
</ul>

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+disable"></a>

### context.disable()
Disables the globe of the current context.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+enable"></a>

### context.enable()
Enables the globe of the current context.

**Kind**: instance method of [<code>Context</code>](#Context)  
<a name="Context+event_modifiedNavigation"></a>

### "modifiedNavigation"
Camera view event.<br/>
Called when the view of the camera has changed (pan, rotate, ...)

**Kind**: event emitted by [<code>Context</code>](#Context)  
<a name="Context+event_startNavigation"></a>

### "startNavigation"
Start navigation.<br/>
Called when navigation is started (by the user or through animation)

**Kind**: event emitted by [<code>Context</code>](#Context)  
<a name="Context+event_endNavigation"></a>

### "endNavigation"
End navigation.<br/>
Called when navigation is ended (by the user or through animation)

**Kind**: event emitted by [<code>Context</code>](#Context)  
<a name="Context+event_startLoad"></a>

### "startLoad"
startLoad.<br/>
Called when a layer start to be loaded

**Kind**: event emitted by [<code>Context</code>](#Context)  
<a name="Context+event_endLoad"></a>

### "endLoad"
endLoad.<br/>
Called when layer end loading

**Kind**: event emitted by [<code>Context</code>](#Context)  
<a name="Context+event_backgroundLayer"></a>

### "backgroundLayer"
backgroundLayer.<br/>
Called when a layer is loaded as background

**Kind**: event emitted by [<code>Context</code>](#Context)  
<a name="Context+event_backgroundSurveyError"></a>

### "backgroundSurveyError"
backgroundSurveyError.<br/>
Called when a layer could not be loaded as background

**Kind**: event emitted by [<code>Context</code>](#Context)  
<a name="Context+event_baseLayersError"></a>

### "baseLayersError"
baseLayersError.<br/>

**Kind**: event emitted by [<code>Context</code>](#Context)  
<a name="Context+event_baseLayersReady"></a>

### "baseLayersReady"
baseLayersReady.<br/>

**Kind**: event emitted by [<code>Context</code>](#Context)  
<a name="Context+event_startBackgroundLoad"></a>

### "startBackgroundLoad"
startBackgroundLoad.<br/>
Called when background layers (imagery and/or elevation) start to be loaded

**Kind**: event emitted by [<code>Context</code>](#Context)  
<a name="Context+event_endBackgroundLoad"></a>

### "endBackgroundLoad"
endBackgroundLoad.<br/>
Called when background layers (imagery and/or elevation) end loading

**Kind**: event emitted by [<code>Context</code>](#Context)  
<a name="Context+features_added"></a>

### "features:added"
features:added.<br/>
Called when data coming from a GeoJSON are added

**Kind**: event emitted by [<code>Context</code>](#Context)  
**Properties**

| Name | Type |
| --- | --- |
| layer | [<code>Layer</code>](#Layer) | 
| features | <code>Object</code> | 

<a name="Context+layer_add"></a>

### "layer:add"
layer:add.<br/>
Called when a layer is added

**Kind**: event emitted by [<code>Context</code>](#Context)  
**See**: [Layer](#Layer)  
<a name="Context+layer_remove"></a>

### "layer:remove"
layer:remove.<br/>
Called when a layer is removed

**Kind**: event emitted by [<code>Context</code>](#Context)  
**See**: [Layer](#Layer)  
<a name="Context+event_modifiedCrs"></a>

### "modifiedCrs"
modifiedCrs.<br/>
Called when a CRS changes

**Kind**: event emitted by [<code>Context</code>](#Context)  
<a name="Crs"></a>

## Crs
CRS is an interface to handle the coordinate reference system, which allows a [Context](#Context) :
<ul>
    <li>to convert 3D position from/to world coordinates</li>
    <li>to compute the local transformation matrix and vectors from this matrix</li>
</ul>
Mizar currently supports the following coordinates reference systems :
<table border="1">
    <tr>
        <td><img src="../doc/images/equatorial.png" width="200px"/></td>
        <td>[EquatorialCrs](#module_Crs.EquatorialCrs)</td>
        <td>Provides an equatorial coordinate reference system</td>
    </tr>
    <tr>
        <td><img src="../doc/images/galactic.png" width="200px"/></td>
        <td>[GalacticCrs](#module_Crs.GalacticCrs)</td>
        <td>Provides a galactic coordinate reference system</td>
    </tr>
    <tr>
        <td></td>
        <td>[Mars2000Crs](#module_Crs.Mars2000Crs)</td>
        <td>Provides a coordinate reference system base on the Mars geoide</td>
    </tr>
    <tr>
        <td><img src="../doc/images/earth.jpg" width="200px"/></td>
        <td>[WGS84Crs](#module_Crs.WGS84Crs)</td>
        <td>Provides a coordinate reference system base on the Earth geoide</td>
    </tr>
    <tr>
        <td></td>
        <td>[ProjectedCrs](#module_Crs.ProjectedCrs)</td>
        <td>Provides a projected coordinate reference system on a map</td>
    </tr>
</table>

In addition to the classes, a [factory](#module_Crs.CoordinateSystemFactory) is available to help for creating
animation. Once the crs is created, the client can handle it by the use of its [interface](#Crs).

**Kind**: global interface  
**See**: [the coordinate reference system package](#module_Crs)  

* [Crs](#Crs)
    * [.isFlat()](#Crs+isFlat) ⇒
    * [.getVerticalAt3D(pos, dest)](#Crs+getVerticalAt3D)
    * [.fromGeoTo3D(geo, dest)](#Crs+fromGeoTo3D) ⇒ <code>Array.&lt;float&gt;</code>
    * [.from3DToGeo(position3d, dest)](#Crs+from3DToGeo) ⇒ <code>Array.&lt;float&gt;</code>
    * [.getLocalTransform(geo, dest)](#Crs+getLocalTransform) ⇒ <code>Array.&lt;float&gt;</code>
    * [.getLHVTransform(geo, dest)](#Crs+getLHVTransform) ⇒ <code>Array.&lt;float&gt;</code>
    * [.getSideVector(matrix, v)](#Crs+getSideVector) ⇒ <code>Array.&lt;float&gt;</code>
    * [.getFrontVector(matrix, v)](#Crs+getFrontVector) ⇒ <code>Array.&lt;float&gt;</code>
    * [.getUpVector(matrix, v)](#Crs+getUpVector) ⇒ <code>Array.&lt;float&gt;</code>
    * [.formatCoordinates(geo)](#Crs+formatCoordinates)
    * [.getGeoide()](#Crs+getGeoide) ⇒ <code>Geoide</code>
    * [.getGeoideName()](#Crs+getGeoideName) ⇒ <code>string</code>
    * [.getType()](#Crs+getType) ⇒ [<code>CRS</code>](#CRS)
    * [.getElevation(globe, geoPos)](#Crs+getElevation) ⇒ <code>float</code>
    * [.getWorldFrom3D(position3d, dest)](#Crs+getWorldFrom3D) ⇒ <code>Array.&lt;float&gt;</code>
    * [.get3DFromWorld(posWorld, dest)](#Crs+get3DFromWorld) ⇒ <code>Array.&lt;float&gt;</code>
    * [.get3DFromWorldInCrs(posWorld, posCrsID, dest)](#Crs+get3DFromWorldInCrs) ⇒ <code>Array.&lt;float&gt;</code>
    * [.getSexagesimalFromDeg(degPos, dest)](#Crs+getSexagesimalFromDeg) ⇒ <code>Array.&lt;string&gt;</code>
    * [.getDecimalDegFromSexagesimal(sexagesimalPos, dest)](#Crs+getDecimalDegFromSexagesimal) ⇒ <code>Array.&lt;float&gt;</code>
    * [.convert(geo, from, to)](#Crs+convert) ⇒ <code>Array.&lt;float&gt;</code>
    * [.fromDegreesToHMS(degree)](#Crs+fromDegreesToHMS) ⇒ <code>string</code>
    * [.fromDegreesToDMS(degree)](#Crs+fromDegreesToDMS) ⇒ <code>string</code>
    * [._setupPosBeforeTrans(posWorld)](#Crs+_setupPosBeforeTrans)
    * [._setupPosAfterTrans(posWorld)](#Crs+_setupPosAfterTrans)
    * [.getGeoBound()](#Crs+getGeoBound) ⇒ [<code>GeoBound</code>](#GeoBound)

<a name="Crs+isFlat"></a>

### crs.isFlat() ⇒
Checks when the CRS is a [ProjectedCrs](ProjectedCrs).
A [ProjectedCrs](ProjectedCrs) projects data on a 2D map.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: True when the CRS is 2D otherwise False  
<a name="Crs+getVerticalAt3D"></a>

### crs.getVerticalAt3D(pos, dest)
Computes the direction or vertical as a unit vector of the same direction as the provided pos.

**Kind**: instance method of [<code>Crs</code>](#Crs)  

| Param | Type | Description |
| --- | --- | --- |
| pos | <code>Array.&lt;float&gt;</code> | the position as a 3D vector |
| dest | <code>Array.&lt;float&gt;</code> | the direction as a 3D vector |

<a name="Crs+fromGeoTo3D"></a>

### crs.fromGeoTo3D(geo, dest) ⇒ <code>Array.&lt;float&gt;</code>
Converts a geographic position to a 3D vector.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;float&gt;</code> - a 3D vector  

| Param | Type | Description |
| --- | --- | --- |
| geo | <code>Array.&lt;float&gt;</code> | geographical position as a (longitude in degree, latitude in degree, distance from surface in meter) |
| dest | <code>Array.&lt;float&gt;</code> | 3D vector |

<a name="Crs+from3DToGeo"></a>

### crs.from3DToGeo(position3d, dest) ⇒ <code>Array.&lt;float&gt;</code>
Converts a 3D vector to geographical position.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;float&gt;</code> - geographical position [long, lat, distance from earth surface]  

| Param | Type | Description |
| --- | --- | --- |
| position3d | <code>Array.&lt;float&gt;</code> | 3D position |
| dest | <code>Array.&lt;float&gt;</code> | geographical position [long, lat, distance from earth surface] |

<a name="Crs+getLocalTransform"></a>

### crs.getLocalTransform(geo, dest) ⇒ <code>Array.&lt;float&gt;</code>
Returns the local transformation.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;float&gt;</code> - Matrix as 16 values  

| Param | Type | Description |
| --- | --- | --- |
| geo | <code>Array.&lt;float&gt;</code> | geographical position |
| dest | <code>Array.&lt;float&gt;</code> | Matrix as 16 values |

<a name="Crs+getLHVTransform"></a>

### crs.getLHVTransform(geo, dest) ⇒ <code>Array.&lt;float&gt;</code>
Returns the LHV transformation.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;float&gt;</code> - Matrix as 16 values  

| Param | Type | Description |
| --- | --- | --- |
| geo | <code>Array.&lt;float&gt;</code> | geographical position |
| dest | <code>Array.&lt;float&gt;</code> | Matrix as 16 values |

<a name="Crs+getSideVector"></a>

### crs.getSideVector(matrix, v) ⇒ <code>Array.&lt;float&gt;</code>
Returns the side (i.e. X) vector from a local transformation

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;float&gt;</code> - Vector as 3 values  

| Param | Type | Description |
| --- | --- | --- |
| matrix | <code>Array.&lt;float&gt;</code> | Matrix as 16 values |
| v | <code>Array.&lt;float&gt;</code> | Vector as 3 values |

<a name="Crs+getFrontVector"></a>

### crs.getFrontVector(matrix, v) ⇒ <code>Array.&lt;float&gt;</code>
Returns the front (i.e. Y) vector from a local transformation

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;float&gt;</code> - Vector as 3 values  

| Param | Type | Description |
| --- | --- | --- |
| matrix | <code>Array.&lt;float&gt;</code> | Matrix as 16 values |
| v | <code>Array.&lt;float&gt;</code> | Vector as 3 values |

<a name="Crs+getUpVector"></a>

### crs.getUpVector(matrix, v) ⇒ <code>Array.&lt;float&gt;</code>
Returns the up (i.e. Z) vector from a local transformation

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;float&gt;</code> - Vector as 3 values  

| Param | Type | Description |
| --- | --- | --- |
| matrix | <code>Array.&lt;float&gt;</code> | Matrix as 16 values |
| v | <code>Array.&lt;float&gt;</code> | Vector as 3 values |

<a name="Crs+formatCoordinates"></a>

### crs.formatCoordinates(geo)
Formats the coordinates according to the coordinate reference system.

**Kind**: instance method of [<code>Crs</code>](#Crs)  

| Param | Type | Description |
| --- | --- | --- |
| geo | <code>Array.&lt;string&gt;</code> | position on the globe in decimal degree |

<a name="Crs+getGeoide"></a>

### crs.getGeoide() ⇒ <code>Geoide</code>
Returns the geoide.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Geoide</code> - the geoide  
<a name="Crs+getGeoideName"></a>

### crs.getGeoideName() ⇒ <code>string</code>
Returns the geoide name.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>string</code> - the geoide name  
<a name="Crs+getType"></a>

### crs.getType() ⇒ [<code>CRS</code>](#CRS)
Returns the name of the coordinate reference system.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: [<code>CRS</code>](#CRS) - name of the coordinate reference system  
<a name="Crs+getElevation"></a>

### crs.getElevation(globe, geoPos) ⇒ <code>float</code>
Returns the elevation in meters at a given position.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>float</code> - the elevation in meters  

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | globe |
| geoPos | <code>Array.&lt;float&gt;</code> | position on the globe in decimal degree |

<a name="Crs+getWorldFrom3D"></a>

### crs.getWorldFrom3D(position3d, dest) ⇒ <code>Array.&lt;float&gt;</code>
Returns the position in the defined CRS from a 3D position.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;float&gt;</code> - the position in the defined coordinate reference system  

| Param | Type | Description |
| --- | --- | --- |
| position3d | <code>Array.&lt;float&gt;</code> | 3D position |
| dest | <code>Array.&lt;float&gt;</code> | the position in the defined coordinate reference system |

<a name="Crs+get3DFromWorld"></a>

### crs.get3DFromWorld(posWorld, dest) ⇒ <code>Array.&lt;float&gt;</code>
Returns the 3D position from the defined CRS.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;float&gt;</code> - the 3D position  

| Param | Type | Description |
| --- | --- | --- |
| posWorld | <code>Array.&lt;float&gt;</code> | the position in the defined CRS |
| dest | <code>Array.&lt;float&gt;</code> | the 3D position |

<a name="Crs+get3DFromWorldInCrs"></a>

### crs.get3DFromWorldInCrs(posWorld, posCrsID, dest) ⇒ <code>Array.&lt;float&gt;</code>
Converts the 3D position from geo position in the current CRS to another CRS.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;float&gt;</code> - the 3D position  

| Param | Type | Description |
| --- | --- | --- |
| posWorld | <code>Array.&lt;float&gt;</code> | geo position in the current coordinate reference system |
| posCrsID | [<code>CRS</code>](#CRS) | ID of the target CRS |
| dest | <code>Array.&lt;float&gt;</code> | the 3D position |

<a name="Crs+getSexagesimalFromDeg"></a>

### crs.getSexagesimalFromDeg(degPos, dest) ⇒ <code>Array.&lt;string&gt;</code>
Returns the position in degree to sexagesimal format.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;string&gt;</code> - the angle in sexagesimal format  

| Param | Type | Description |
| --- | --- | --- |
| degPos | <code>Array.&lt;float&gt;</code> | the geo position in decimal degree |
| dest | <code>Array.&lt;string&gt;</code> | the angle in sexagesimal format |

<a name="Crs+getDecimalDegFromSexagesimal"></a>

### crs.getDecimalDegFromSexagesimal(sexagesimalPos, dest) ⇒ <code>Array.&lt;float&gt;</code>
Returns the geo position in decimal degree from sexagesimal format.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;float&gt;</code> - the geo position in decimal degree  

| Param | Type | Description |
| --- | --- | --- |
| sexagesimalPos | <code>Array.&lt;string&gt;</code> | sexagesimal geo position |
| dest | <code>Array.&lt;float&gt;</code> | the geo position in decimal degree |

<a name="Crs+convert"></a>

### crs.convert(geo, from, to) ⇒ <code>Array.&lt;float&gt;</code>
Converts a position from a CRS to another CRS.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>Array.&lt;float&gt;</code> - the position in the target CRS  

| Param | Type | Description |
| --- | --- | --- |
| geo | <code>Array.&lt;float&gt;</code> | geo position |
| from | [<code>CRS</code>](#CRS) | the source CRS |
| to | [<code>CRS</code>](#CRS) | the target CRS |

<a name="Crs+fromDegreesToHMS"></a>

### crs.fromDegreesToHMS(degree) ⇒ <code>string</code>
Converts an angle to HMS.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>string</code> - HMS  

| Param | Description |
| --- | --- |
| degree | an angle in decimal degree |

<a name="Crs+fromDegreesToDMS"></a>

### crs.fromDegreesToDMS(degree) ⇒ <code>string</code>
Converts an angle to DMS

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: <code>string</code> - DMS  

| Param | Description |
| --- | --- |
| degree | an angle in decimal degree |

<a name="Crs+_setupPosBeforeTrans"></a>

### crs._setupPosBeforeTrans(posWorld)
Setups the position before the transformation.
posWorld is changed.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Access**: protected  

| Param | Type |
| --- | --- |
| posWorld | <code>Array.&lt;float&gt;</code> | 

<a name="Crs+_setupPosAfterTrans"></a>

### crs._setupPosAfterTrans(posWorld)
Setups the position after the transformation.
posWorld is changed.

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Access**: protected  

| Param | Type |
| --- | --- |
| posWorld | <code>Array.&lt;float&gt;</code> | 

<a name="Crs+getGeoBound"></a>

### crs.getGeoBound() ⇒ [<code>GeoBound</code>](#GeoBound)
Returns the geo bound of the given coordinate reference system

**Kind**: instance method of [<code>Crs</code>](#Crs)  
**Returns**: [<code>GeoBound</code>](#GeoBound) - the geo bound  
<a name="Globe"></a>

## Globe
Globe is an interface to handle all WebGL objects through a [Context](#Context). Globe is able :
<ul>
    <li>to draw layers,</li>
    <li>to render layers,</li>
    <li>to dispose layers and WebGL objects,</li>
    <li>to transform (longitude,latitude) from/to pixel coordinates</li>
</ul>

The pixel coordinates are expressed in the canvas frame, i.e. (0,0) corresponds to the lower-left corner of the pixel.
The geo-position coordinates(longitude,latitude) are expressed in decimal degree in their defined coordinate reference
system.

In Mizar, it exists two kinds of globes :
<table border="1">
    <tr>
        <td><img src="../doc/images/nav_astro.png" width="200px"/></td>
        <td>[Sky](#module_Globe.Sky)</td>
        <td>Provides two grids to handle data according to their coordinate reference system : Equatorial, Galactic.
        Then the globe renders the two grids in the same time.</td>
    </tr>
    <tr>
        <td><img src="../doc/images/nav_planet.png" width="200px"/></td>
        <td>[Planet](#module_Globe.Planet)</td>
        <td>Provides only one grid to handle data in the reference frame of the planet</td>
    </tr>
</table>

In addition to the classes, a [factory](#module_Globe.GlobeFactory) is available to help for creating
globe. Once the globe is created, the client can handle it by the use of its [interface](#Globe).

**Kind**: global interface  
**See**: [the globe package](#module_Globe)  

* [Globe](#Globe)
    * [.isSky()](#Globe+isSky) ⇒ <code>boolean</code>
    * [.getType()](#Globe+getType) ⇒ [<code>GLOBE</code>](#GLOBE)
    * [.setBaseImagery(layer)](#Globe+setBaseImagery)
    * [.getBaseImagery()](#Globe+getBaseImagery) ⇒ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
    * [.setBaseElevation()](#Globe+setBaseElevation) ⇒ <code>WMSElevationLayer</code> \| <code>WCSElevationLayer</code>
    * [.getBaseElevation()](#Globe+getBaseElevation) ⇒ <code>WMSElevationLayer</code> \| <code>WCSElevationLayer</code>
    * [.addLayer(layer)](#Globe+addLayer)
    * [.removeLayer(layer)](#Globe+removeLayer)
    * [.addAnimation(anim)](#Globe+addAnimation)
    * [.removeAnimation(anim)](#Globe+removeAnimation)
    * [.getElevation(lon, lat)](#Globe+getElevation) ⇒ <code>float</code>
    * [.getViewportGeoBound(transformCallback)](#Globe+getViewportGeoBound) ⇒ [<code>GeoBound</code>](#GeoBound)
    * [.getLonLatFromPixel(x, y)](#Globe+getLonLatFromPixel) ⇒ <code>Array.&lt;float&gt;</code> \| <code>null</code>
    * [.getPixelFromLonLat(lon, lat)](#Globe+getPixelFromLonLat) ⇒ <code>Array.&lt;int&gt;</code> \| <code>null</code>
    * [.setCoordinateSystem(coordinateSystem)](#Globe+setCoordinateSystem)
    * [.getCoordinateSystem()](#Globe+getCoordinateSystem) ⇒ [<code>Crs</code>](#Crs)
    * [.getRenderStats()](#Globe+getRenderStats) ⇒ <code>string</code>
    * [.getRenderContext()](#Globe+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
    * [.setRenderContext(context)](#Globe+setRenderContext)
    * [.getTileManager()](#Globe+getTileManager) ⇒ <code>TileManager</code>
    * [.dispose()](#Globe+dispose)
    * [.destroy()](#Globe+destroy)
    * [.refresh()](#Globe+refresh)
    * [.isEnabled()](#Globe+isEnabled) ⇒ <code>boolean</code>
    * [.enable()](#Globe+enable)
    * [.disable()](#Globe+disable)

<a name="Globe+isSky"></a>

### globe.isSky() ⇒ <code>boolean</code>
Checks if the globe is a [sky](#module_Globe.Sky) or a [planet](#module_Globe.Planet)

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: <code>boolean</code> - True when the globe is a sky otherwise false  
<a name="Globe+getType"></a>

### globe.getType() ⇒ [<code>GLOBE</code>](#GLOBE)
Returns the type of globe.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: [<code>GLOBE</code>](#GLOBE) - type of globe  
<a name="Globe+setBaseImagery"></a>

### globe.setBaseImagery(layer)
Registers the layer as a background raster and attach it to the globe.<br/>
When a raster layer is already set, this layer is replaced by the new one.

**Kind**: instance method of [<code>Globe</code>](#Globe)  

| Param | Type | Description |
| --- | --- | --- |
| layer | [<code>AbstractRasterLayer</code>](#AbstractRasterLayer) | raster layer to use |

<a name="Globe+getBaseImagery"></a>

### globe.getBaseImagery() ⇒ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
Returns the background raster as a layer.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: [<code>AbstractRasterLayer</code>](#AbstractRasterLayer) - the raster layer  
<a name="Globe+setBaseElevation"></a>

### globe.setBaseElevation() ⇒ <code>WMSElevationLayer</code> \| <code>WCSElevationLayer</code>
Registers the elevation layer and attach it to the globe.<br/>
When an elevation layer is already set, this layer is replaced by the new one

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: <code>WMSElevationLayer</code> \| <code>WCSElevationLayer</code> - the layer used  
<a name="Globe+getBaseElevation"></a>

### globe.getBaseElevation() ⇒ <code>WMSElevationLayer</code> \| <code>WCSElevationLayer</code>
Returns the elevation layer.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: <code>WMSElevationLayer</code> \| <code>WCSElevationLayer</code> - the layer used  
<a name="Globe+addLayer"></a>

### globe.addLayer(layer)
Registers a new layer to globe to be visualized on the globe.<br/>

When the layer is added, an internal ID is generated to the layer based on an autoincrement value.
Once the layer is added, the globe is rendered. According to the visible attribute of the layer,
the layer is automatically shown on the globe.

The layer can be mainly a raster or a set of vectors.<br/>
In the vector case, the data is located in the <i>url</i> attribute of the layer object. In addition to the URL, 
a <i>callback</i> attribute can be applied to the data.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Emits**: [<code>layer:add</code>](#Context+layer_add)  

| Param | Type | Description |
| --- | --- | --- |
| layer | [<code>Layer</code>](#Layer) | the layer to add |

<a name="Globe+removeLayer"></a>

### globe.removeLayer(layer)
Removes a layer.

The layer is set to unvisible. Then it is detached to the globe.
The globe is rendered to remove the layer from the globe.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Emits**: [<code>layer:remove</code>](#Context+layer_remove)  

| Param | Type | Description |
| --- | --- | --- |
| layer | [<code>Layer</code>](#Layer) | the layer to remove |

<a name="Globe+addAnimation"></a>

### globe.addAnimation(anim)
Adds an animation to be played later on.

**Kind**: instance method of [<code>Globe</code>](#Globe)  

| Param | Type | Description |
| --- | --- | --- |
| anim | [<code>Animation</code>](#Animation) | the animation to add |

<a name="Globe+removeAnimation"></a>

### globe.removeAnimation(anim)
Removes an animation.

**Kind**: instance method of [<code>Globe</code>](#Globe)  

| Param | Type | Description |
| --- | --- | --- |
| anim | [<code>Animation</code>](#Animation) | the animation to remove |

<a name="Globe+getElevation"></a>

### globe.getElevation(lon, lat) ⇒ <code>float</code>
Returns the elevation in meters at a geo position at the defined coordinate reference system.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: <code>float</code> - the elevation in meter at the position [lon,lat]  

| Param | Type | Description |
| --- | --- | --- |
| lon | <code>float</code> | the longitude in degree |
| lat | <code>float</code> | the latitude in degree |

<a name="Globe+getViewportGeoBound"></a>

### globe.getViewportGeoBound(transformCallback) ⇒ [<code>GeoBound</code>](#GeoBound)
Returns the viewport geo bound.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: [<code>GeoBound</code>](#GeoBound) - the geo bound of the viewport  

| Param | Description |
| --- | --- |
| transformCallback | Callback transforming the frustum/globe intersection coordinates if needed |

<a name="Globe+getLonLatFromPixel"></a>

### globe.getLonLatFromPixel(x, y) ⇒ <code>Array.&lt;float&gt;</code> \| <code>null</code>
Returns the geo position [longitude, latitude] in degree from a pixel.<br/>
The pixel is expressed in the canvas frame, i.e. (0,0) corresponds to the lower-left corner of the pixel.
The geo position is expressed in the defined coordinate reference system.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: <code>Array.&lt;float&gt;</code> \| <code>null</code> - an array of two numbers [lon,lat] or null if the pixel is not on the globe  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>int</code> | the pixel x coordinate |
| y | <code>int</code> | the pixel y coordinate |

<a name="Globe+getPixelFromLonLat"></a>

### globe.getPixelFromLonLat(lon, lat) ⇒ <code>Array.&lt;int&gt;</code> \| <code>null</code>
Returns the pixel coordinates from geo position [longitude, latitude] in degree in the defined coordinate reference
system.<br/>
The pixel is expressed in the canvas frame, i.e. (0,0) corresponds to the lower-left corner of the pixel

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: <code>Array.&lt;int&gt;</code> \| <code>null</code> - an array of two numbers [x,y] or null if the pixel is not on the globe  

| Param | Type | Description |
| --- | --- | --- |
| lon | <code>float</code> | the longitude in decimal degree |
| lat | <code>float</code> | the latitude in decimal degree |

<a name="Globe+setCoordinateSystem"></a>

### globe.setCoordinateSystem(coordinateSystem)
Sets the coordinate reference system

**Kind**: instance method of [<code>Globe</code>](#Globe)  

| Param | Type | Description |
| --- | --- | --- |
| coordinateSystem | [<code>Crs</code>](#Crs) | the coordinate reference system |

<a name="Globe+getCoordinateSystem"></a>

### globe.getCoordinateSystem() ⇒ [<code>Crs</code>](#Crs)
Returns the coordinate reference system.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: [<code>Crs</code>](#Crs) - the coordinate reference system  
<a name="Globe+getRenderStats"></a>

### globe.getRenderStats() ⇒ <code>string</code>
Displays some rendering statistics.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: <code>string</code> - the statistics  
<a name="Globe+getRenderContext"></a>

### globe.getRenderContext() ⇒ [<code>RenderContext</code>](#RenderContext)
Returns the rendering context.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: [<code>RenderContext</code>](#RenderContext) - the rendering context  
<a name="Globe+setRenderContext"></a>

### globe.setRenderContext(context)
Sets the rendering context.

**Kind**: instance method of [<code>Globe</code>](#Globe)  

| Param | Type | Description |
| --- | --- | --- |
| context | [<code>RenderContext</code>](#RenderContext) | the rendering context |

<a name="Globe+getTileManager"></a>

### globe.getTileManager() ⇒ <code>TileManager</code>
Returns the tile manager.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: <code>TileManager</code> - Tile manager  
<a name="Globe+dispose"></a>

### globe.dispose()
Cleans up every reference to gl objects and unloads all tiles

**Kind**: instance method of [<code>Globe</code>](#Globe)  
<a name="Globe+destroy"></a>

### globe.destroy()
Destroys the globe.
The globe is destroyed by :
<ul>
    <li>cleaning up every reference to gl objects and unloads all tiles</li>
    <li>Removing the renderer from all the tiles</li>
</ul>

**Kind**: instance method of [<code>Globe</code>](#Globe)  
<a name="Globe+refresh"></a>

### globe.refresh()
Refreshes rendering, must be called when canvas size is modified.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
<a name="Globe+isEnabled"></a>

### globe.isEnabled() ⇒ <code>boolean</code>
Checks if the globe rendering is enabled.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
**Returns**: <code>boolean</code> - True when the globe rendering is enabled whereas False  
<a name="Globe+enable"></a>

### globe.enable()
Enables the globe.
This is used to enable the sky when we use the sphere to map the data. In this way,
we see the globe and the sky in the same time.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
<a name="Globe+disable"></a>

### globe.disable()
Disables the globe.

This method is only overloaded by the sky to make disable the sky when the planet
is projected on a map.

**Kind**: instance method of [<code>Globe</code>](#Globe)  
<a name="Tracker"></a>

## Tracker
Interface to handle tracker

**Kind**: global interface  

* [Tracker](#Tracker)
    * [.update(event)](#Tracker+update)
    * [.compute(geoPosition)](#Tracker+compute)
    * [.attachTo(globeContext)](#Tracker+attachTo)
    * [.detach()](#Tracker+detach)

<a name="Tracker+update"></a>

### tracker.update(event)
Update the tracker

**Kind**: instance method of [<code>Tracker</code>](#Tracker)  

| Param |
| --- |
| event | 

<a name="Tracker+compute"></a>

### tracker.compute(geoPosition)
Compute from geoPosition

**Kind**: instance method of [<code>Tracker</code>](#Tracker)  

| Param | Type |
| --- | --- |
| geoPosition | <code>Array.&lt;float&gt;</code> | 

<a name="Tracker+attachTo"></a>

### tracker.attachTo(globeContext)
Attaches the tracker to the globe

**Kind**: instance method of [<code>Tracker</code>](#Tracker)  

| Param | Type | Description |
| --- | --- | --- |
| globeContext | <code>globe</code> | globe |

<a name="Tracker+detach"></a>

### tracker.detach()
Detaches from the globe

**Kind**: instance method of [<code>Tracker</code>](#Tracker)  
<a name="Layer"></a>

## Layer
Layer is an interface to get access to the layer data model.

In addition to the classes, a [factory](#module_Layer.LayerFactory) is available to help for creating
layer. Once the layer is created, the client can handle it by the use of its [interface](#Layer).

**Kind**: global interface  
**See**: [the layer package](#module_Layer)  

* [Layer](#Layer)
    * [.getGlobe()](#Layer+getGlobe) ⇒ [<code>Globe</code>](#Globe)
    * [.getID()](#Layer+getID) ⇒ <code>string</code>
    * [.getName()](#Layer+getName) ⇒ <code>string</code>
    * [.getAttribution()](#Layer+getAttribution) ⇒ <code>string</code>
    * [.getCopyrightUrl()](#Layer+getCopyrightUrl) ⇒ <code>string</code>
    * [.getAck()](#Layer+getAck) ⇒ <code>string</code>
    * [.getIcon()](#Layer+getIcon) ⇒ <code>string</code>
    * [.getDescription()](#Layer+getDescription) ⇒ <code>string</code>
    * [.isVisible()](#Layer+isVisible) ⇒ <code>boolean</code>
    * [.setVisible(arg)](#Layer+setVisible)
    * [.getOpacity()](#Layer+getOpacity) ⇒ <code>float</code>
    * [.setOpacity(arg)](#Layer+setOpacity)
    * [.getProperties()](#Layer+getProperties) ⇒ <code>Object</code>
    * [.getType()](#Layer+getType) ⇒ <code>string</code>
    * [.isPickable()](#Layer+isPickable) ⇒ <code>boolean</code>
    * [.isType(type)](#Layer+isType) ⇒ <code>boolean</code>
    * [.getServices()](#Layer+getServices) ⇒ <code>Array.&lt;string&gt;</code>
    * [.getDataType()](#Layer+getDataType) ⇒ [<code>GEOMETRY</code>](#GEOMETRY)
    * [.getFormat()](#Layer+getFormat) ⇒ <code>string</code>
    * [.getCoordinateSystem()](#Layer+getCoordinateSystem) ⇒ [<code>Crs</code>](#Crs)
    * [.getBaseURl()](#Layer+getBaseURl) ⇒ <code>string</code>
    * [.isDeletable()](#Layer+isDeletable) ⇒ <code>boolean</code>
    * [.getColor()](#Layer+getColor) ⇒ <code>Array.&lt;int&gt;</code>
    * [.getStyle()](#Layer+getStyle) ⇒ [<code>FeatureStyle</code>](#FeatureStyle)
    * [.getAvailableServices()](#Layer+getAvailableServices) ⇒ <code>Array.&lt;Object&gt;</code>
    * [.isBackground()](#Layer+isBackground)
    * [._attach(g)](#Layer+_attach)
    * [._detach()](#Layer+_detach)
    * ["visibility:changed"](#Layer+visibility_changed)
    * ["opacity:changed"](#Layer+opacity_changed)

<a name="Layer+getGlobe"></a>

### layer.getGlobe() ⇒ [<code>Globe</code>](#Globe)
Returns the globe.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+getID"></a>

### layer.getID() ⇒ <code>string</code>
Returns the identifier.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+getName"></a>

### layer.getName() ⇒ <code>string</code>
Returns the layer's name.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+getAttribution"></a>

### layer.getAttribution() ⇒ <code>string</code>
Returns the attribution

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+getCopyrightUrl"></a>

### layer.getCopyrightUrl() ⇒ <code>string</code>
Returns the copyright URL

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+getAck"></a>

### layer.getAck() ⇒ <code>string</code>
Returns the acknowledgement.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+getIcon"></a>

### layer.getIcon() ⇒ <code>string</code>
Returns the icon's url.<br/>
By default, a default image is returned.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+getDescription"></a>

### layer.getDescription() ⇒ <code>string</code>
Returns the layer description.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+isVisible"></a>

### layer.isVisible() ⇒ <code>boolean</code>
Check whether the layer is visible.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+setVisible"></a>

### layer.setVisible(arg)
Sets visible the layer.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Throws**:

- <code>TypeError</code> Will throw an error when arg is not a boolean

**Emits**: [<code>visibility:changed</code>](#Layer+visibility_changed)  

| Param | Type | Description |
| --- | --- | --- |
| arg | <code>Boolean</code> | True when the layer is displayed on the globe otherwise false |

<a name="Layer+getOpacity"></a>

### layer.getOpacity() ⇒ <code>float</code>
Returns the opacity.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Returns**: <code>float</code> - A value between [0..1]  
<a name="Layer+setOpacity"></a>

### layer.setOpacity(arg)
Sets the opacity.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Throws**:

- <code>TypeError</code> Will throw an error when arg is not a number in [0..1]

**Emits**: [<code>opacity:changed</code>](#Layer+opacity_changed)  

| Param | Type | Description |
| --- | --- | --- |
| arg | <code>float</code> | A value between [0..1], 0 is transparent |

<a name="Layer+getProperties"></a>

### layer.getProperties() ⇒ <code>Object</code>
Returns the properties.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Returns**: <code>Object</code> - properties  
<a name="Layer+getType"></a>

### layer.getType() ⇒ <code>string</code>
Returns the type of layer

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+isPickable"></a>

### layer.isPickable() ⇒ <code>boolean</code>
Checks whether the layer is pickable

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+isType"></a>

### layer.isType(type) ⇒ <code>boolean</code>
Check the type of the layer

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Returns**: <code>boolean</code> - Result  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>String</code> | Type to check |

<a name="Layer+getServices"></a>

### layer.getServices() ⇒ <code>Array.&lt;string&gt;</code>
Returns the services related to the layer

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+getDataType"></a>

### layer.getDataType() ⇒ [<code>GEOMETRY</code>](#GEOMETRY)
Returns the data type for vector layers.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+getFormat"></a>

### layer.getFormat() ⇒ <code>string</code>
Returns the format for raster layer

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Returns**: <code>string</code> - the format  
<a name="Layer+getCoordinateSystem"></a>

### layer.getCoordinateSystem() ⇒ [<code>Crs</code>](#Crs)
Returns the coordinate reference system of the layer.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Returns**: [<code>Crs</code>](#Crs) - the coordinate reference system of the layer  
<a name="Layer+getBaseURl"></a>

### layer.getBaseURl() ⇒ <code>string</code>
Returns the base URL

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Returns**: <code>string</code> - the base URL  
<a name="Layer+isDeletable"></a>

### layer.isDeletable() ⇒ <code>boolean</code>
Returns true when the layer is deletable by the client

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Returns**: <code>boolean</code> - true when the layer is deletable by the client otherwise false  
<a name="Layer+getColor"></a>

### layer.getColor() ⇒ <code>Array.&lt;int&gt;</code>
Returns the layer's color

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Returns**: <code>Array.&lt;int&gt;</code> - color in rgba  
<a name="Layer+getStyle"></a>

### layer.getStyle() ⇒ [<code>FeatureStyle</code>](#FeatureStyle)
Returns the style.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Returns**: [<code>FeatureStyle</code>](#FeatureStyle) - the style  
<a name="Layer+getAvailableServices"></a>

### layer.getAvailableServices() ⇒ <code>Array.&lt;Object&gt;</code>
Returns the available services related to the layer.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Returns**: <code>Array.&lt;Object&gt;</code> - the available services  
<a name="Layer+isBackground"></a>

### layer.isBackground()
Returns true when the layer is set as background otherwise false.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
<a name="Layer+_attach"></a>

### layer._attach(g)
Attachs the raster layer to the planet.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Access**: protected  

| Param | Type | Description |
| --- | --- | --- |
| g | [<code>Globe</code>](#Globe) | globe |

<a name="Layer+_detach"></a>

### layer._detach()
Detaches the vector layer from the planet.

**Kind**: instance method of [<code>Layer</code>](#Layer)  
**Access**: protected  
<a name="Layer+visibility_changed"></a>

### "visibility:changed"
visibility:changed.<br/>
Called when the visibility of a layer changes

**Kind**: event emitted by [<code>Layer</code>](#Layer)  
<a name="Layer+opacity_changed"></a>

### "opacity:changed"
opacity:changed.<br/>
Called when the opacity of a layer changes

**Kind**: event emitted by [<code>Layer</code>](#Layer)  
<a name="Navigation"></a>

## Navigation
Navigation is an interface that provides some methods used to control the camera.
<table border="1">
    <tr>
        <td><img src="../doc/images/nav_astro.png" width="200px"/></td>
        <td>[AstroNavigation](#module_Navigation.AstroNavigation)</td>
        <td>Provides a camera located at the center of the scene. The camera is inside the globe.
        It is used to view the sky</td>
    </tr>
    <tr>
        <td><img src="../doc/images/nav_planet.png" width="200px"/></td>
        <td>[PlanetNavigation](#module_Navigation.PlanetNavigation)</td>
        <td>Provides a camera, located outside the globe and looking at the globe. It is used to view a planet</td>
    </tr>
    <tr>
        <td><img src="../doc/images/nav_flat.png" width="200px"/></td>
        <td>[FlatNavigation](#module_Navigation.FlatNavigation)</td>
        <td>Provides a camera to navigate on a 2D map - Only available in a Planet context</td>
    </tr>
</table>

**Kind**: global interface  
**See**: [the navigation package](#module_Navigation)  

* [Navigation](#Navigation)
    * [.getType()](#Navigation+getType) ⇒ [<code>NAVIGATION</code>](#NAVIGATION)
    * [.getOptions()](#Navigation+getOptions) ⇒ <code>Object</code>
    * [.start()](#Navigation+start)
    * [.stop()](#Navigation+stop)
    * [.stopAnimations()](#Navigation+stopAnimations)
    * [.getFov()](#Navigation+getFov) ⇒ <code>Array.&lt;float&gt;</code>
    * [.moveUpTo(vec, [duration])](#Navigation+moveUpTo)
    * [.getCenter()](#Navigation+getCenter) ⇒ <code>Array.&lt;float&gt;</code>
    * [.rotate(dx, dy)](#Navigation+rotate)
    * [.pan(dx, dy)](#Navigation+pan)
    * [.zoom(delta, scale)](#Navigation+zoom)
    * [.zoomTo(geoPos, options)](#Navigation+zoomTo)
    * [.toViewMatrix(mat, fov, duration, callback)](#Navigation+toViewMatrix)
    * [.getRenderContext()](#Navigation+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
    * [.setRenderContext(renderContext)](#Navigation+setRenderContext)
    * [.applyLocalRotation()](#Navigation+applyLocalRotation)
    * [.computeViewMatrix()](#Navigation+computeViewMatrix)

<a name="Navigation+getType"></a>

### navigation.getType() ⇒ [<code>NAVIGATION</code>](#NAVIGATION)
Returns the [type](#NAVIGATION) of navigation.

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  
**Returns**: [<code>NAVIGATION</code>](#NAVIGATION) - the type of navigation  
<a name="Navigation+getOptions"></a>

### navigation.getOptions() ⇒ <code>Object</code>
Returns the navigation's options at the initialisation.

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  
**Returns**: <code>Object</code> - Options  
<a name="Navigation+start"></a>

### navigation.start()
Starts the navigation.

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  
<a name="Navigation+stop"></a>

### navigation.stop()
Stops the navigation.

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  
<a name="Navigation+stopAnimations"></a>

### navigation.stopAnimations()
Stops the animations.

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  
<a name="Navigation+getFov"></a>

### navigation.getFov() ⇒ <code>Array.&lt;float&gt;</code>
Returns the field of view in decimal degree.

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  
**Returns**: <code>Array.&lt;float&gt;</code> - the Field of view [fov along width, fov along height]  
<a name="Navigation+moveUpTo"></a>

### navigation.moveUpTo(vec, [duration])
Moves up vector.

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| vec | <code>Array.&lt;float&gt;</code> |  | 3D Vector |
| [duration] | <code>int</code> | <code>1000</code> | Duration of animation in milliseconds |

<a name="Navigation+getCenter"></a>

### navigation.getCenter() ⇒ <code>Array.&lt;float&gt;</code>
Returns the center of the field of view.

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  
**Returns**: <code>Array.&lt;float&gt;</code> - the center in decimal degree of the field of view [longitude, latitude]  
<a name="Navigation+rotate"></a>

### navigation.rotate(dx, dy)
Rotates the camera.

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  

| Param | Type | Description |
| --- | --- | --- |
| dx | <code>float</code> | Window delta x |
| dy | <code>float</code> | Window delta y |

<a name="Navigation+pan"></a>

### navigation.pan(dx, dy)
Pans the camera to a direction up/down or left/right with the same distance from the object

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  

| Param | Type | Description |
| --- | --- | --- |
| dx | <code>float</code> | Window direction left/right |
| dy | <code>float</code> | Window direction up/down |

<a name="Navigation+zoom"></a>

### navigation.zoom(delta, scale)
Applies zooming.

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  

| Param | Type | Description |
| --- | --- | --- |
| delta | <code>float</code> | Delta zoom |
| scale | <code>float</code> | Scale |

<a name="Navigation+zoomTo"></a>

### navigation.zoomTo(geoPos, options)
Zooms to a 2D position (longitude, latitude).

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  

| Param | Type | Description |
| --- | --- | --- |
| geoPos | <code>Array.&lt;float&gt;</code> | spatial position in decimal degree [longitude, latitude] |
| options | <code>Object</code> | options for the selected navigation |

<a name="Navigation+toViewMatrix"></a>

### navigation.toViewMatrix(mat, fov, duration, callback)
Basic animation from current view matrix to the given one

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  

| Param | Type | Description |
| --- | --- | --- |
| mat | <code>Array.&lt;Object&gt;</code> | Destination view matrix (array of 16) |
| fov | <code>int</code> | Final zooming fov in degrees |
| duration | <code>int</code> | Duration of animation in milliseconds |
| callback | <code>function</code> | Callback on the end of animation |

<a name="Navigation+getRenderContext"></a>

### navigation.getRenderContext() ⇒ [<code>RenderContext</code>](#RenderContext)
Returns the rendering context.

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  
**Returns**: [<code>RenderContext</code>](#RenderContext) - the rendering context  
<a name="Navigation+setRenderContext"></a>

### navigation.setRenderContext(renderContext)
Sets the rendering context

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  

| Param | Type | Description |
| --- | --- | --- |
| renderContext | [<code>RenderContext</code>](#RenderContext) | the rendering context to set |

<a name="Navigation+applyLocalRotation"></a>

### navigation.applyLocalRotation()
Applies to rotation matrix

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  
<a name="Navigation+computeViewMatrix"></a>

### navigation.computeViewMatrix()
Computes the view matrix

**Kind**: instance method of [<code>Navigation</code>](#Navigation)  
<a name="Projection"></a>

## Projection
Projection is an interface that provides many methods used to represent the 3-dimensional surface of the earth or
other round body on a 2-dimensional plane in cartography. The creation of a map projection involves two steps :
<ul>
    <li>selection of a [model for the shape of the body](#Projection+getGeoBound) (choosing between a sphere or
    ellipsoid),</li>
    <li>transform [planetographic coordinates to plane coordinates](#Projection+project).</li>
</ul>
Mizar owns different types of projection, which is used to represent a planet on a 2D map.
<table border="1">
    <tr>
        <td><img src="../doc/images/aitoff.png" width="200px"/></td>
        <td>[AitoffProjection](#module_Projection.AitoffProjection)</td>
        <td>Provides a AITOFF projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/august.png" width="200px"/></td>
        <td>[AugustProjection](#module_Projection.AugustProjection)</td>
        <td>Provides an august projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/azimuth.png" width="200px"/></td>
        <td>[AzimuthProjection](#module_Projection.AzimuthProjection)</td>
        <td>Provides an azimuth projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/mercator.png" width="200px"/></td>
        <td>[MercatorProjection](#module_Projection.MercatorProjection)</td>
        <td>Provides a mercator projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/mollweide.png" width="200px"/></td>
        <td>[MollweideProjection](#module_Projection.MollweideProjection)</td>
        <td>Provides a mollweide projection</td>
    </tr>
    <tr>
        <td><img src="../doc/images/platecarré.png" width="200px"/></td>
        <td>[PlateProjection](#module_Projection.PlateProjection)</td>
        <td>Provides a plate carrée projection</td>
    </tr>
</table>

**Kind**: global interface  
**See**: [the projection package](#module_Projection)  

* [Projection](#Projection)
    * [.getProjectionCenter()](#Projection+getProjectionCenter) ⇒ <code>Array.&lt;float&gt;</code>
    * [.getGeoBound()](#Projection+getGeoBound) ⇒ [<code>GeoBound</code>](#GeoBound)
    * [.unProject(position3d, dest)](#Projection+unProject) ⇒ <code>Array.&lt;float&gt;</code>
    * [.project(geoPos, dest)](#Projection+project) ⇒ <code>Array.&lt;float&gt;</code>

<a name="Projection+getProjectionCenter"></a>

### projection.getProjectionCenter() ⇒ <code>Array.&lt;float&gt;</code>
Returns the projection center.

**Kind**: instance method of [<code>Projection</code>](#Projection)  
**Returns**: <code>Array.&lt;float&gt;</code> - the projection center (longitude in degree, latitude in degree)  
<a name="Projection+getGeoBound"></a>

### projection.getGeoBound() ⇒ [<code>GeoBound</code>](#GeoBound)
Returns the geobound

**Kind**: instance method of [<code>Projection</code>](#Projection)  
<a name="Projection+unProject"></a>

### projection.unProject(position3d, dest) ⇒ <code>Array.&lt;float&gt;</code>
Unprojects coordinates from a given 2D map to world coordinates

**Kind**: instance method of [<code>Projection</code>](#Projection)  
**Returns**: <code>Array.&lt;float&gt;</code> - physical position (longitude in degree, latitude in degree, altitude in meter)  

| Param | Type | Description |
| --- | --- | --- |
| position3d | <code>Array.&lt;float&gt;</code> | 3D position on the map (x in pixel, y in pixel, altitude in meter) |
| dest | <code>Array.&lt;float&gt;</code> | physical position (longitude in degree, latitude in degree, altitude in meter) |

<a name="Projection+project"></a>

### projection.project(geoPos, dest) ⇒ <code>Array.&lt;float&gt;</code>
Projects the world coordinates to a given 2D map

**Kind**: instance method of [<code>Projection</code>](#Projection)  
**Returns**: <code>Array.&lt;float&gt;</code> - position on the map (x in pixel, y in pixel, altitude in meter)  

| Param | Type | Description |
| --- | --- | --- |
| geoPos | <code>Array.&lt;float&gt;</code> | physical position (longitude in degree, latitude in degree, altitude in meter) |
| dest | <code>Array.&lt;float&gt;</code> | position on the map (x in pixel, y in pixel, altitude in meter) |

<a name="Provider"></a>

## Provider
Provider is an interface that provides methods to load file, which are not supported by Mizar.

**Kind**: global interface  

* [Provider](#Provider)
    * *[.loadFiles()](#Provider+loadFiles)*
    * [.handleFeatures()](#Provider+handleFeatures)
    * [.loadFiles(layer, configuration)](#Provider+loadFiles)
    * [.handleFeatures(layer)](#Provider+handleFeatures)

<a name="Provider+loadFiles"></a>

### *provider.loadFiles()*
**Kind**: instance abstract method of [<code>Provider</code>](#Provider)  
<a name="Provider+handleFeatures"></a>

### provider.handleFeatures()
**Kind**: instance method of [<code>Provider</code>](#Provider)  
<a name="Provider+loadFiles"></a>

### provider.loadFiles(layer, configuration)
Loads a specific file passed from configuration

**Kind**: instance method of [<code>Provider</code>](#Provider)  

| Param | Type |
| --- | --- |
| layer | [<code>Layer</code>](#Layer) | 
| configuration | <code>Object</code> | 

<a name="Provider+handleFeatures"></a>

### provider.handleFeatures(layer)
Process data and add them to the layer

**Kind**: instance method of [<code>Provider</code>](#Provider)  

| Param | Type |
| --- | --- |
| layer | [<code>Layer</code>](#Layer) | 

<a name="ReverseNameResolver"></a>

## ReverseNameResolver
API allowing to retry an information from a geo picking

**Kind**: global interface  

* [ReverseNameResolver](#ReverseNameResolver)
    * [.handle(options)](#ReverseNameResolver+handle)
    * [.remove()](#ReverseNameResolver+remove)

<a name="ReverseNameResolver+handle"></a>

### reverseNameResolver.handle(options)
Code to execute when the service is request to get the information

**Kind**: instance method of [<code>ReverseNameResolver</code>](#ReverseNameResolver)  

| Param | Description |
| --- | --- |
| options | options |

<a name="ReverseNameResolver+remove"></a>

### reverseNameResolver.remove()
Code to execute when remove

**Kind**: instance method of [<code>ReverseNameResolver</code>](#ReverseNameResolver)  
<a name="NameResolver"></a>

## NameResolver
API allowing to search object name and zoom to it

**Kind**: global interface  

* [NameResolver](#NameResolver)
    * [.handle(options)](#NameResolver+handle)
    * [.remove()](#NameResolver+remove)

<a name="NameResolver+handle"></a>

### nameResolver.handle(options)
Queries a service based on an object name.

**Kind**: instance method of [<code>NameResolver</code>](#NameResolver)  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | Search configuration |
| options.objectName | <code>string</code> | Searched name |
| options.onError | <code>function</code> | Callback function when error |
| options.onComplete | <code>function</code> | Callback function when finish |
| options.onSuccess | <code>function</code> | Callback function when success |
| options.searchLayer | <code>function</code> | Layer where the research is done |
| options.zoomTo | <code>function</code> | ZoomTo function |

<a name="NameResolver+remove"></a>

### nameResolver.remove()
Code to execute when remove

**Kind**: instance method of [<code>NameResolver</code>](#NameResolver)  
<a name="Mizar"></a>

## Mizar
Creates an instance of the Mizar API.

**Kind**: global class  

* [Mizar](#Mizar)
    * [new Mizar(options)](#new_Mizar_new)
    * [new Mizar(options)](#new_Mizar_new)
    * _instance_
        * [.AnimationFactory](#Mizar+AnimationFactory)
        * [.ServiceFactory](#Mizar+ServiceFactory)
        * [.ProviderFactory](#Mizar+ProviderFactory)
        * [.VERSION](#Mizar+VERSION)
        * [.ANIMATION](#Mizar+ANIMATION)
        * [.LAYER](#Mizar+LAYER)
        * [.GEOMETRY](#Mizar+GEOMETRY)
        * [.NAVIGATION](#Mizar+NAVIGATION)
        * [.CONTEXT](#Mizar+CONTEXT)
        * [.PROJECTION](#Mizar+PROJECTION)
        * [.CRS](#Mizar+CRS)
        * [.SERVICE](#Mizar+SERVICE)
        * [.UTILITY](#Mizar+UTILITY)
        * [.PROVIDER](#Mizar+PROVIDER)
        * [.AnimationFactory](#Mizar+AnimationFactory)
        * [.ServiceFactory](#Mizar+ServiceFactory)
        * [.ProviderFactory](#Mizar+ProviderFactory)
        * [.VERSION](#Mizar+VERSION)
        * [.ANIMATION](#Mizar+ANIMATION)
        * [.LAYER](#Mizar+LAYER)
        * [.GEOMETRY](#Mizar+GEOMETRY)
        * [.NAVIGATION](#Mizar+NAVIGATION)
        * [.CONTEXT](#Mizar+CONTEXT)
        * [.PROJECTION](#Mizar+PROJECTION)
        * [.CRS](#Mizar+CRS)
        * [.SERVICE](#Mizar+SERVICE)
        * [.UTILITY](#Mizar+UTILITY)
        * [.PROVIDER](#Mizar+PROVIDER)
        * [.getSkyContext()](#Mizar+getSkyContext) ⇒ <code>SkyContext</code> \| <code>null</code>
        * [.getPlanetContext()](#Mizar+getPlanetContext) ⇒ <code>PlanetContext</code> \| <code>null</code>
        * [.getActivatedContext()](#Mizar+getActivatedContext) ⇒ <code>PlanetContext</code> \| <code>SkyContext</code>
        * [.setActivatedContext(contextMode)](#Mizar+setActivatedContext)
        * [.getRenderContext()](#Mizar+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
        * [.getOptions()](#Mizar+getOptions) ⇒ [<code>parameters</code>](#Mizar.parameters)
        * [.getCrs()](#Mizar+getCrs) ⇒ [<code>Crs</code>](#Crs)
        * [.setCrs(coordinateSystem)](#Mizar+setCrs)
        * [.createContext(contextMode, options)](#Mizar+createContext)
        * [.toggleDimension()](#Mizar+toggleDimension)
        * [.toggleContext(gwLayer, options, callback)](#Mizar+toggleContext)
        * [.getSkyLayers()](#Mizar+getSkyLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getPlanetLayers()](#Mizar+getPlanetLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getLayers(mode)](#Mizar+getLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getAllLayers()](#Mizar+getAllLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getLayerByID(layerID, mode)](#Mizar+getLayerByID) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
        * [.getLayerByName(layerName, mode)](#Mizar+getLayerByName) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
        * [.addLayer(layerDescription, [layerPlanet])](#Mizar+addLayer) ⇒ <code>string</code>
        * [.removeLayer(layerID, mode)](#Mizar+removeLayer) ⇒ <code>boolean</code>
        * [.setBackgroundLayer(layerName, mode)](#Mizar+setBackgroundLayer) ⇒ <code>boolean</code>
        * [.setBackgroundLayerByID(layerID, mode)](#Mizar+setBackgroundLayerByID) ⇒ <code>boolean</code>
        * [.setBaseElevation(layerName, mode)](#Mizar+setBaseElevation) ⇒ <code>boolean</code>
        * [.searchOnLayerDescription(query, mode)](#Mizar+searchOnLayerDescription) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.searchSkyLayer(query)](#Mizar+searchSkyLayer) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.searchPlanetLayer(query)](#Mizar+searchPlanetLayer) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.registerNoStandardDataProvider(type, loadFunc, mode)](#Mizar+registerNoStandardDataProvider)
        * [.createStats(options)](#Mizar+createStats) ⇒ [<code>Stats</code>](#Stats)
        * [.render()](#Mizar+render)
        * [.dispose()](#Mizar+dispose)
        * [.destroy()](#Mizar+destroy)
        * [.getSkyContext()](#Mizar+getSkyContext) ⇒ <code>SkyContext</code> \| <code>null</code>
        * [.getPlanetContext()](#Mizar+getPlanetContext) ⇒ <code>PlanetContext</code> \| <code>null</code>
        * [.getActivatedContext()](#Mizar+getActivatedContext) ⇒ <code>PlanetContext</code> \| <code>SkyContext</code>
        * [.setActivatedContext(contextMode)](#Mizar+setActivatedContext)
        * [.getRenderContext()](#Mizar+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
        * [.getOptions()](#Mizar+getOptions) ⇒ [<code>parameters</code>](#Mizar.parameters)
        * [.getCrs()](#Mizar+getCrs) ⇒ [<code>Crs</code>](#Crs)
        * [.setCrs(coordinateSystem)](#Mizar+setCrs)
        * [.createContext(contextMode, options)](#Mizar+createContext)
        * [.toggleDimension()](#Mizar+toggleDimension)
        * [.toggleContext(gwLayer, options, callback)](#Mizar+toggleContext)
        * [.getSkyLayers()](#Mizar+getSkyLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getPlanetLayers()](#Mizar+getPlanetLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getLayers(mode)](#Mizar+getLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getAllLayers()](#Mizar+getAllLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getLayerByID(layerID, mode)](#Mizar+getLayerByID) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
        * [.getLayerByName(layerName, mode)](#Mizar+getLayerByName) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
        * [.addLayer(layerDescription, [layerPlanet])](#Mizar+addLayer) ⇒ <code>string</code>
        * [.removeLayer(layerID, mode)](#Mizar+removeLayer) ⇒ <code>boolean</code>
        * [.setBackgroundLayer(layerName, mode)](#Mizar+setBackgroundLayer) ⇒ <code>boolean</code>
        * [.setBackgroundLayerByID(layerID, mode)](#Mizar+setBackgroundLayerByID) ⇒ <code>boolean</code>
        * [.setBaseElevation(layerName, mode)](#Mizar+setBaseElevation) ⇒ <code>boolean</code>
        * [.searchOnLayerDescription(query, mode)](#Mizar+searchOnLayerDescription) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.searchSkyLayer(query)](#Mizar+searchSkyLayer) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.searchPlanetLayer(query)](#Mizar+searchPlanetLayer) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.registerNoStandardDataProvider(type, loadFunc, mode)](#Mizar+registerNoStandardDataProvider)
        * [.createStats(options)](#Mizar+createStats) ⇒ [<code>Stats</code>](#Stats)
        * [.render()](#Mizar+render)
        * [.dispose()](#Mizar+dispose)
        * [.destroy()](#Mizar+destroy)
    * _static_
        * [.inputParameters](#Mizar.inputParameters) : <code>Object</code>
        * [.parameters](#Mizar.parameters) : <code>Object</code>
        * [.inputConfiguration](#Mizar.inputConfiguration) : <code>Object</code>
        * [.configuration](#Mizar.configuration) : [<code>inputConfiguration</code>](#Mizar.inputConfiguration)
        * [.inputParameters](#Mizar.inputParameters) : <code>Object</code>
        * [.parameters](#Mizar.parameters) : <code>Object</code>
        * [.inputConfiguration](#Mizar.inputConfiguration) : <code>Object</code>
        * [.configuration](#Mizar.configuration) : [<code>inputConfiguration</code>](#Mizar.inputConfiguration)

<a name="new_Mizar_new"></a>

### new Mizar(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>inputParameters</code>](#Mizar.inputParameters) | Configuration for Mizar |

<a name="new_Mizar_new"></a>

### new Mizar(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>inputParameters</code>](#Mizar.inputParameters) | Configuration for Mizar |

<a name="Mizar+AnimationFactory"></a>

### mizar.AnimationFactory
Creates an [animation](#module_Animation.AnimationFactory)

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+ServiceFactory"></a>

### mizar.ServiceFactory
Creates a service

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+ProviderFactory"></a>

### mizar.ProviderFactory
Creates a provider

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+VERSION"></a>

### mizar.VERSION
Static variable, API version.<br/>
[SemVer](http://semver.org/) concept is used for versioning

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+ANIMATION"></a>

### mizar.ANIMATION
Static variable, supported [animation](#ANIMATION) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+LAYER"></a>

### mizar.LAYER
Static variable, supported [layer](#LAYER) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+GEOMETRY"></a>

### mizar.GEOMETRY
Static variable, supported [geometry](#GEOMETRY) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+NAVIGATION"></a>

### mizar.NAVIGATION
Static variable, supported [navigation](#NAVIGATION) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+CONTEXT"></a>

### mizar.CONTEXT
Static variable, supported [context](#CONTEXT) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+PROJECTION"></a>

### mizar.PROJECTION
Static variable, supported [projection](#PROJECTION) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+CRS"></a>

### mizar.CRS
Static variable, supported [coordinate reference system](#CRS) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+SERVICE"></a>

### mizar.SERVICE
Static variable, supported [service](#SERVICE) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+UTILITY"></a>

### mizar.UTILITY
Static variable, supported [utility](#UTILITY) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+PROVIDER"></a>

### mizar.PROVIDER
Static variable, supported [provider](#PROVIDER) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+AnimationFactory"></a>

### mizar.AnimationFactory
Creates an [animation](#module_Animation.AnimationFactory)

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+ServiceFactory"></a>

### mizar.ServiceFactory
Creates a service

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+ProviderFactory"></a>

### mizar.ProviderFactory
Creates a provider

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+VERSION"></a>

### mizar.VERSION
Static variable, API version.<br/>
[SemVer](http://semver.org/) concept is used for versioning

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+ANIMATION"></a>

### mizar.ANIMATION
Static variable, supported [animation](#ANIMATION) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+LAYER"></a>

### mizar.LAYER
Static variable, supported [layer](#LAYER) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+GEOMETRY"></a>

### mizar.GEOMETRY
Static variable, supported [geometry](#GEOMETRY) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+NAVIGATION"></a>

### mizar.NAVIGATION
Static variable, supported [navigation](#NAVIGATION) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+CONTEXT"></a>

### mizar.CONTEXT
Static variable, supported [context](#CONTEXT) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+PROJECTION"></a>

### mizar.PROJECTION
Static variable, supported [projection](#PROJECTION) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+CRS"></a>

### mizar.CRS
Static variable, supported [coordinate reference system](#CRS) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+SERVICE"></a>

### mizar.SERVICE
Static variable, supported [service](#SERVICE) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+UTILITY"></a>

### mizar.UTILITY
Static variable, supported [utility](#UTILITY) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+PROVIDER"></a>

### mizar.PROVIDER
Static variable, supported [provider](#PROVIDER) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+getSkyContext"></a>

### mizar.getSkyContext() ⇒ <code>SkyContext</code> \| <code>null</code>
Returns the sky context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+getPlanetContext"></a>

### mizar.getPlanetContext() ⇒ <code>PlanetContext</code> \| <code>null</code>
Returns the planet context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+getActivatedContext"></a>

### mizar.getActivatedContext() ⇒ <code>PlanetContext</code> \| <code>SkyContext</code>
Returns the selected context

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+setActivatedContext"></a>

### mizar.setActivatedContext(contextMode)
Selects the context as default context according to the [context mode](#CONTEXT).<br/>
Once a context is selected, methods can be applied to it.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- <code>RangeError</code> contextMode not valid - a valid contextMode is included in the list [CONTEXT](#CONTEXT)

**Emits**: <code>Mizar#mizarMode:toggle</code>  

| Param | Type | Description |
| --- | --- | --- |
| contextMode | [<code>CONTEXT</code>](#CONTEXT) | select one context among [context](#CONTEXT) |

<a name="Mizar+getRenderContext"></a>

### mizar.getRenderContext() ⇒ [<code>RenderContext</code>](#RenderContext)
Returns the rendering context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>RenderContext</code>](#RenderContext) - the rendering context  
<a name="Mizar+getOptions"></a>

### mizar.getOptions() ⇒ [<code>parameters</code>](#Mizar.parameters)
Returns the options

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>parameters</code>](#Mizar.parameters) - - Mizar's options  
<a name="Mizar+getCrs"></a>

### mizar.getCrs() ⇒ [<code>Crs</code>](#Crs)
Returns the coordinate reference system related to the selected [context](#CONTEXT)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Crs</code>](#Crs) - the coordinate reference system  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)

<a name="Mizar+setCrs"></a>

### mizar.setCrs(coordinateSystem)
Sets the coordinate reference system related to the selected [context](#CONTEXT)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)*


| Param | Type | Description |
| --- | --- | --- |
| coordinateSystem | [<code>configuration</code>](#AbstractProjection.configuration) \| [<code>azimuth_configuration</code>](#AbstractProjection.azimuth_configuration) \| [<code>mercator_configuration</code>](#AbstractProjection.mercator_configuration) | coordinate system description |

<a name="Mizar+createContext"></a>

### mizar.createContext(contextMode, options)
Creates a context according to the [context mode](#CONTEXT).<br/>
The created context is selected automatically as default context. The rendering context for the new
context is retrieved from the previous context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- <code>RangeError</code> contextMode not valid - a valid contextMode is included in the list [CONTEXT](#CONTEXT)

**Emits**: <code>Mizar#mizarMode:toggle</code>  

| Param | Type | Description |
| --- | --- | --- |
| contextMode | [<code>CONTEXT</code>](#CONTEXT) | Select on context among [context](#CONTEXT) |
| options | [<code>skyContext</code>](#AbstractContext.skyContext) \| [<code>planetContext</code>](#AbstractContext.planetContext) | Options for the context, See options.planetContext or options.skycontext configuration for [Mizar](#Mizar) |

<a name="Mizar+toggleDimension"></a>

### mizar.toggleDimension()
Switches 2D <--> 3D, only for planetary context. <br/>
When this method is used in a sky context, and exception is thrown

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- "Not implemented" - Will throw an exception for Sky mode. In this version, the sky cannot be projected in 2D

<a name="Mizar+toggleContext"></a>

### mizar.toggleContext(gwLayer, options, callback)
Switches planetary <---> sky context

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Emits**: <code>Mizar#mizarMode:toggle</code>  

| Param | Type | Description |
| --- | --- | --- |
| gwLayer | <code>PlanetLayer</code> | planet layer |
| options | [<code>planetContext</code>](#AbstractContext.planetContext) | options for the planet |
| callback | [<code>toggleContextCallback</code>](#toggleContextCallback) | Call at the end of the toggle |

<a name="Mizar+getSkyLayers"></a>

### mizar.getSkyLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the sky layers, which have been added by [addLayer](#Mizar+addLayer).

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
<a name="Mizar+getPlanetLayers"></a>

### mizar.getPlanetLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the planet layers, which have been added by [addLayer](#Mizar+addLayer)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
<a name="Mizar+getLayers"></a>

### mizar.getLayers(mode) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the layers for a specific context.<br/>
When no context is specified, the layers from the selected context are returned.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+getAllLayers"></a>

### mizar.getAllLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns all the layers regardless of the [context](#CONTEXT).

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
<a name="Mizar+getLayerByID"></a>

### mizar.getLayerByID(layerID, mode) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
Returns the layer by its ID according to the [context](#CONTEXT).<br/>
When no context is specified, the layer from the selected context is returned.<br/>
The ID is a unique layer identifier, which is returned when the layer description is [added](#Mizar+addLayer)
to Mizar

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Layer</code>](#Layer) \| <code>undefined</code> - The layer or undefined when the layer is not found  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerID |  | Layer's ID |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+getLayerByName"></a>

### mizar.getLayerByName(layerName, mode) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
Returns the layer by its name according to the [context](#CONTEXT).<br/>
When no context is specified, the layer from the selected context is returned.<br/>
<b>Note:</b> The name may not be unique. In this case, the first layer having this name is returned

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Layer</code>](#Layer) \| <code>undefined</code> - the layer or undefined when the layer is not found  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Layer's name, provided in the layer description when the layer is [added](#Mizar+addLayer) |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+addLayer"></a>

### mizar.addLayer(layerDescription, [layerPlanet]) ⇒ <code>string</code>
Adds a layer according to the selected [context](#CONTEXT).<br/>
When layerPlanet is not provided, then the layer is added to the selected context otherwise the layer
is added to the layerPlanet.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>string</code> - a unique identifier  
**See**

- [AtmosphereLayer](#module_Layer.AtmosphereLayer) : A layer to create an atmosphere on a planet.
- [BingLayer](#module_Layer.BingLayer): The Microsoft service proving a WMTS server.
- [CoordinateGridLayer](#module_Layer.CoordinateGridLayer) : A layer to create a grid on the sky
- [GeoJSONLayer](#module_Layer.GeoJsonLayer) : A layer to add a GeoJSON on the globe
- [GroundOverlayLayer](#module_Layer.GroundOverlayLayer) : A layer to draw an image overlay draped onto the terrain
- [HipsCatLayer](#module_Layer.HipsCatLayer) : A layer to draw a HIPS catalogue
- [HipsFitsLayer](#module_Layer.HipsFitsLayer) : A layer to draw an Hips Fits
- [HipsGraphicLayer](#module_Layer.HipsGraphicLayer) : A layer to draw a Hips JPEG/PNG
- [MocLayer](#module_Layer.MocLayer) : A layer to draw a multi-order-coverage index
- [OpenSearchLayer](#module_Layer.OpenSearchLayer) : A layer to draw the result from an open search service
- [OSMLayer](#module_Layer.OSMLayer) : A layer to display data coming from OpenStreetMap server
- [PlanetLayer](#module_Layer.PlanetLayer) : A layer to save all layers of a planet
- [TileWireframeLayer](#module_Layer.TileWireframeLayer) : A layer to draw a grid on the planet
- [VectorLayer](#module_Layer.VectorLayer) : A layer to draw a vector
- [WCSElevationLayer](#module_Layer.WCSElevationLayer) : A layer to draw the elevation
- [WMSElevationLayer](#module_Layer.WMSElevationLayer) : A layer to draw the elevation
- [WMSLayer](#module_Layer.WMSLayer) : A layer to draw images coming from the WMS server
- [WMTSLayer](#module_Layer.WMTSLayer) : A layer to draw predefined tiles coming from a WMTS server
- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)

**Todo**

- [ ] Bug to fix : PlanetLayer should use this function to create layer when the context changes


| Param | Type | Description |
| --- | --- | --- |
| layerDescription | <code>Object</code> | See the base properties [configuration](#AbstractLayer.configuration) and a specific layer for specific properties |
| [layerPlanet] | <code>PlanetLayer</code> | the planet with which the layer must be linked |

<a name="Mizar+removeLayer"></a>

### mizar.removeLayer(layerID, mode) ⇒ <code>boolean</code>
Removes a layer by its ID according to the [context](#CONTEXT).<br/>
When no context is specified, then the function is applied on the selected context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the layer is added otherwise False  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerID | <code>string</code> | Layer's ID |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+setBackgroundLayer"></a>

### mizar.setBackgroundLayer(layerName, mode) ⇒ <code>boolean</code>
Sets the background layer according to the selected context.<br/>
When no context is specified, then the function is applied on the selected context.<br/>
<b>Note 1:</b> The name is not a unique identifier. The first layer matching at this name is returned<br/>
<b>Note 2:</b> The layer must be [added](#Mizar+addLayer) before

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the layer is set as background otherwise False  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Layer's name, which has been provided in the layer description |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+setBackgroundLayerByID"></a>

### mizar.setBackgroundLayerByID(layerID, mode) ⇒ <code>boolean</code>
Sets the background layer by ID according to the [context](#CONTEXT).<br/>
When no context is specified, then the function is applied on the selected context.
<b>Note:</b> The layer must be [added](#Mizar+addLayer) before

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the layer is set as background otherwise False  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerID | <code>string</code> | Unique layer identifier. |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied. |

<a name="Mizar+setBaseElevation"></a>

### mizar.setBaseElevation(layerName, mode) ⇒ <code>boolean</code>
Sets the base elevation by its layer's name according to the [context](#CONTEXT).<br/>
When no context is specified, then the function is applied on the selected context.
<b>Note:</b> The layer must be [added](#Mizar+addLayer) before

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the base elevation is set otherwise false  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Name of the layer |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+searchOnLayerDescription"></a>

### mizar.searchOnLayerDescription(query, mode) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Looks through each value in the list according to the context, returning an array of all the values that match the query.<br/>
The query is performed on the name and the description of each layer.<br/>
When no context is specified, the function is applied on the selected context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query on the layer'name or description |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the query is run. |

<a name="Mizar+searchSkyLayer"></a>

### mizar.searchSkyLayer(query) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Looks through each value in the sky layers, returning an array of all the values that match the query.<br/>
The query is performed on the name and the description of each layer

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - An array of layers matching the constraint  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query on the layer'name or description |

<a name="Mizar+searchPlanetLayer"></a>

### mizar.searchPlanetLayer(query) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Looks through each value in the planets layers, returning an array of all the values that match the query.<br/>
The query is performed on the name and the description of each layer

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - An array of layers matching the constraint  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query on the layer'name or description |

<a name="Mizar+registerNoStandardDataProvider"></a>

### mizar.registerNoStandardDataProvider(type, loadFunc, mode)
Registers no standard data provider in a predefined context.<br/>
When no context is specified, the function is applied to the selected context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | data provider key |
| loadFunc | <code>function</code> | Function to convert the data |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context |

**Example** *(Registers planets on the sky)*  
```js
  var planetProvider = ProviderFactory.create(Mizar.PROVIDER.Planet);
  this.registerNoStandardDataProvider("planets", planetProvider.loadFiles);
```
<a name="Mizar+createStats"></a>

### mizar.createStats(options) ⇒ [<code>Stats</code>](#Stats)
Creates and get Stats Object

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | Configuration properties for stats. See [Stats](#Stats) for options |

<a name="Mizar+render"></a>

### mizar.render()
Renders the canvas.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+dispose"></a>

### mizar.dispose()
Disposes the Mizar's contexts (planet and sky)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+destroy"></a>

### mizar.destroy()
Destroys Mizar

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+getSkyContext"></a>

### mizar.getSkyContext() ⇒ <code>SkyContext</code> \| <code>null</code>
Returns the sky context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+getPlanetContext"></a>

### mizar.getPlanetContext() ⇒ <code>PlanetContext</code> \| <code>null</code>
Returns the planet context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+getActivatedContext"></a>

### mizar.getActivatedContext() ⇒ <code>PlanetContext</code> \| <code>SkyContext</code>
Returns the selected context

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+setActivatedContext"></a>

### mizar.setActivatedContext(contextMode)
Selects the context as default context according to the [context mode](#CONTEXT).<br/>
Once a context is selected, methods can be applied to it.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- <code>RangeError</code> contextMode not valid - a valid contextMode is included in the list [CONTEXT](#CONTEXT)

**Emits**: <code>Mizar#mizarMode:toggle</code>  

| Param | Type | Description |
| --- | --- | --- |
| contextMode | [<code>CONTEXT</code>](#CONTEXT) | select one context among [context](#CONTEXT) |

<a name="Mizar+getRenderContext"></a>

### mizar.getRenderContext() ⇒ [<code>RenderContext</code>](#RenderContext)
Returns the rendering context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>RenderContext</code>](#RenderContext) - the rendering context  
<a name="Mizar+getOptions"></a>

### mizar.getOptions() ⇒ [<code>parameters</code>](#Mizar.parameters)
Returns the options

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>parameters</code>](#Mizar.parameters) - - Mizar's options  
<a name="Mizar+getCrs"></a>

### mizar.getCrs() ⇒ [<code>Crs</code>](#Crs)
Returns the coordinate reference system related to the selected [context](#CONTEXT)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Crs</code>](#Crs) - the coordinate reference system  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)

<a name="Mizar+setCrs"></a>

### mizar.setCrs(coordinateSystem)
Sets the coordinate reference system related to the selected [context](#CONTEXT)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)*


| Param | Type | Description |
| --- | --- | --- |
| coordinateSystem | [<code>configuration</code>](#AbstractProjection.configuration) \| [<code>azimuth_configuration</code>](#AbstractProjection.azimuth_configuration) \| [<code>mercator_configuration</code>](#AbstractProjection.mercator_configuration) | coordinate system description |

<a name="Mizar+createContext"></a>

### mizar.createContext(contextMode, options)
Creates a context according to the [context mode](#CONTEXT).<br/>
The created context is selected automatically as default context. The rendering context for the new
context is retrieved from the previous context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- <code>RangeError</code> contextMode not valid - a valid contextMode is included in the list [CONTEXT](#CONTEXT)

**Emits**: <code>Mizar#mizarMode:toggle</code>  

| Param | Type | Description |
| --- | --- | --- |
| contextMode | [<code>CONTEXT</code>](#CONTEXT) | Select on context among [context](#CONTEXT) |
| options | [<code>skyContext</code>](#AbstractContext.skyContext) \| [<code>planetContext</code>](#AbstractContext.planetContext) | Options for the context, See options.planetContext or options.skycontext configuration for [Mizar](#Mizar) |

<a name="Mizar+toggleDimension"></a>

### mizar.toggleDimension()
Switches 2D <--> 3D, only for planetary context. <br/>
When this method is used in a sky context, and exception is thrown

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- "Not implemented" - Will throw an exception for Sky mode. In this version, the sky cannot be projected in 2D

<a name="Mizar+toggleContext"></a>

### mizar.toggleContext(gwLayer, options, callback)
Switches planetary <---> sky context

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Emits**: <code>Mizar#mizarMode:toggle</code>  

| Param | Type | Description |
| --- | --- | --- |
| gwLayer | <code>PlanetLayer</code> | planet layer |
| options | [<code>planetContext</code>](#AbstractContext.planetContext) | options for the planet |
| callback | [<code>toggleContextCallback</code>](#toggleContextCallback) | Call at the end of the toggle |

<a name="Mizar+getSkyLayers"></a>

### mizar.getSkyLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the sky layers, which have been added by [addLayer](#Mizar+addLayer).

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
<a name="Mizar+getPlanetLayers"></a>

### mizar.getPlanetLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the planet layers, which have been added by [addLayer](#Mizar+addLayer)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
<a name="Mizar+getLayers"></a>

### mizar.getLayers(mode) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the layers for a specific context.<br/>
When no context is specified, the layers from the selected context are returned.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+getAllLayers"></a>

### mizar.getAllLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns all the layers regardless of the [context](#CONTEXT).

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
<a name="Mizar+getLayerByID"></a>

### mizar.getLayerByID(layerID, mode) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
Returns the layer by its ID according to the [context](#CONTEXT).<br/>
When no context is specified, the layer from the selected context is returned.<br/>
The ID is a unique layer identifier, which is returned when the layer description is [added](#Mizar+addLayer)
to Mizar

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Layer</code>](#Layer) \| <code>undefined</code> - The layer or undefined when the layer is not found  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerID |  | Layer's ID |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+getLayerByName"></a>

### mizar.getLayerByName(layerName, mode) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
Returns the layer by its name according to the [context](#CONTEXT).<br/>
When no context is specified, the layer from the selected context is returned.<br/>
<b>Note:</b> The name may not be unique. In this case, the first layer having this name is returned

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Layer</code>](#Layer) \| <code>undefined</code> - the layer or undefined when the layer is not found  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Layer's name, provided in the layer description when the layer is [added](#Mizar+addLayer) |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+addLayer"></a>

### mizar.addLayer(layerDescription, [layerPlanet]) ⇒ <code>string</code>
Adds a layer according to the selected [context](#CONTEXT).<br/>
When layerPlanet is not provided, then the layer is added to the selected context otherwise the layer
is added to the layerPlanet.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>string</code> - a unique identifier  
**See**

- [AtmosphereLayer](#module_Layer.AtmosphereLayer) : A layer to create an atmosphere on a planet.
- [BingLayer](#module_Layer.BingLayer): The Microsoft service proving a WMTS server.
- [CoordinateGridLayer](#module_Layer.CoordinateGridLayer) : A layer to create a grid on the sky
- [GeoJSONLayer](#module_Layer.GeoJsonLayer) : A layer to add a GeoJSON on the globe
- [GroundOverlayLayer](#module_Layer.GroundOverlayLayer) : A layer to draw an image overlay draped onto the terrain
- [HipsCatLayer](#module_Layer.HipsCatLayer) : A layer to draw a HIPS catalogue
- [HipsFitsLayer](#module_Layer.HipsFitsLayer) : A layer to draw an Hips Fits
- [HipsGraphicLayer](#module_Layer.HipsGraphicLayer) : A layer to draw a Hips JPEG/PNG
- [MocLayer](#module_Layer.MocLayer) : A layer to draw a multi-order-coverage index
- [OpenSearchLayer](#module_Layer.OpenSearchLayer) : A layer to draw the result from an open search service
- [OSMLayer](#module_Layer.OSMLayer) : A layer to display data coming from OpenStreetMap server
- [PlanetLayer](#module_Layer.PlanetLayer) : A layer to save all layers of a planet
- [TileWireframeLayer](#module_Layer.TileWireframeLayer) : A layer to draw a grid on the planet
- [VectorLayer](#module_Layer.VectorLayer) : A layer to draw a vector
- [WCSElevationLayer](#module_Layer.WCSElevationLayer) : A layer to draw the elevation
- [WMSElevationLayer](#module_Layer.WMSElevationLayer) : A layer to draw the elevation
- [WMSLayer](#module_Layer.WMSLayer) : A layer to draw images coming from the WMS server
- [WMTSLayer](#module_Layer.WMTSLayer) : A layer to draw predefined tiles coming from a WMTS server
- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)

**Todo**

- [ ] Bug to fix : PlanetLayer should use this function to create layer when the context changes


| Param | Type | Description |
| --- | --- | --- |
| layerDescription | <code>Object</code> | See the base properties [configuration](#AbstractLayer.configuration) and a specific layer for specific properties |
| [layerPlanet] | <code>PlanetLayer</code> | the planet with which the layer must be linked |

<a name="Mizar+removeLayer"></a>

### mizar.removeLayer(layerID, mode) ⇒ <code>boolean</code>
Removes a layer by its ID according to the [context](#CONTEXT).<br/>
When no context is specified, then the function is applied on the selected context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the layer is added otherwise False  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerID | <code>string</code> | Layer's ID |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+setBackgroundLayer"></a>

### mizar.setBackgroundLayer(layerName, mode) ⇒ <code>boolean</code>
Sets the background layer according to the selected context.<br/>
When no context is specified, then the function is applied on the selected context.<br/>
<b>Note 1:</b> The name is not a unique identifier. The first layer matching at this name is returned<br/>
<b>Note 2:</b> The layer must be [added](#Mizar+addLayer) before

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the layer is set as background otherwise False  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Layer's name, which has been provided in the layer description |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+setBackgroundLayerByID"></a>

### mizar.setBackgroundLayerByID(layerID, mode) ⇒ <code>boolean</code>
Sets the background layer by ID according to the [context](#CONTEXT).<br/>
When no context is specified, then the function is applied on the selected context.
<b>Note:</b> The layer must be [added](#Mizar+addLayer) before

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the layer is set as background otherwise False  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerID | <code>string</code> | Unique layer identifier. |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied. |

<a name="Mizar+setBaseElevation"></a>

### mizar.setBaseElevation(layerName, mode) ⇒ <code>boolean</code>
Sets the base elevation by its layer's name according to the [context](#CONTEXT).<br/>
When no context is specified, then the function is applied on the selected context.
<b>Note:</b> The layer must be [added](#Mizar+addLayer) before

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the base elevation is set otherwise false  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Name of the layer |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+searchOnLayerDescription"></a>

### mizar.searchOnLayerDescription(query, mode) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Looks through each value in the list according to the context, returning an array of all the values that match the query.<br/>
The query is performed on the name and the description of each layer.<br/>
When no context is specified, the function is applied on the selected context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query on the layer'name or description |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the query is run. |

<a name="Mizar+searchSkyLayer"></a>

### mizar.searchSkyLayer(query) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Looks through each value in the sky layers, returning an array of all the values that match the query.<br/>
The query is performed on the name and the description of each layer

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - An array of layers matching the constraint  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query on the layer'name or description |

<a name="Mizar+searchPlanetLayer"></a>

### mizar.searchPlanetLayer(query) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Looks through each value in the planets layers, returning an array of all the values that match the query.<br/>
The query is performed on the name and the description of each layer

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - An array of layers matching the constraint  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query on the layer'name or description |

<a name="Mizar+registerNoStandardDataProvider"></a>

### mizar.registerNoStandardDataProvider(type, loadFunc, mode)
Registers no standard data provider in a predefined context.<br/>
When no context is specified, the function is applied to the selected context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | data provider key |
| loadFunc | <code>function</code> | Function to convert the data |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context |

**Example** *(Registers planets on the sky)*  
```js
  var planetProvider = ProviderFactory.create(Mizar.PROVIDER.Planet);
  this.registerNoStandardDataProvider("planets", planetProvider.loadFiles);
```
<a name="Mizar+createStats"></a>

### mizar.createStats(options) ⇒ [<code>Stats</code>](#Stats)
Creates and get Stats Object

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | Configuration properties for stats. See [Stats](#Stats) for options |

<a name="Mizar+render"></a>

### mizar.render()
Renders the canvas.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+dispose"></a>

### mizar.dispose()
Disposes the Mizar's contexts (planet and sky)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+destroy"></a>

### mizar.destroy()
Destroys Mizar

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar.inputParameters"></a>

### Mizar.inputParameters : <code>Object</code>
Input Mizar parameters

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> \| <code>string</code> | div ID or div element |
| configuration | [<code>inputConfiguration</code>](#Mizar.inputConfiguration) | Mizar global configuration |
| skyContext | [<code>skyContext</code>](#AbstractContext.skyContext) | Sky context configuration |
| planetContext | [<code>planetContext</code>](#AbstractContext.planetContext) | Planet context configuration |

<a name="Mizar.parameters"></a>

### Mizar.parameters : <code>Object</code>
Mizar parameters

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> \| <code>string</code> | div ID or div element |
| configuration | [<code>configuration</code>](#Mizar.configuration) | Mizar global configuration |
| skyContext | [<code>skyContext</code>](#AbstractContext.skyContext) | Sky context configuration |
| planetContext | [<code>planetContext</code>](#AbstractContext.planetContext) | Planet context configuration |

<a name="Mizar.inputConfiguration"></a>

### Mizar.inputConfiguration : <code>Object</code>
Mizar configuration

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| mizarBaseUrl | <code>string</code> |  | Used to access to MizarWidget resources |
| debug | <code>boolean</code> | <code>false</code> | Debug mode |
| isMobile | <code>boolean</code> | <code>false</code> | Mobile support |
| positionTracker | [<code>position_configuration</code>](#AbstractTracker.position_configuration) |  | Position tracker configuration |
| elevationTracker | [<code>elevation_configuration</code>](#AbstractTracker.elevation_configuration) |  | Elevation tracker configuration |
| registry | <code>Object</code> |  | Hips service registry |
| registry.hips | <code>string</code> |  | Hips Registry |

<a name="Mizar.configuration"></a>

### Mizar.configuration : [<code>inputConfiguration</code>](#Mizar.inputConfiguration)
Mizar configuration

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| mizarAPIUrl | <code>string</code> | URL of this script, used to reference shaders and CSS of Mizar API |

<a name="Mizar.inputParameters"></a>

### Mizar.inputParameters : <code>Object</code>
Input Mizar parameters

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> \| <code>string</code> | div ID or div element |
| configuration | [<code>inputConfiguration</code>](#Mizar.inputConfiguration) | Mizar global configuration |
| skyContext | [<code>skyContext</code>](#AbstractContext.skyContext) | Sky context configuration |
| planetContext | [<code>planetContext</code>](#AbstractContext.planetContext) | Planet context configuration |

<a name="Mizar.parameters"></a>

### Mizar.parameters : <code>Object</code>
Mizar parameters

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> \| <code>string</code> | div ID or div element |
| configuration | [<code>configuration</code>](#Mizar.configuration) | Mizar global configuration |
| skyContext | [<code>skyContext</code>](#AbstractContext.skyContext) | Sky context configuration |
| planetContext | [<code>planetContext</code>](#AbstractContext.planetContext) | Planet context configuration |

<a name="Mizar.inputConfiguration"></a>

### Mizar.inputConfiguration : <code>Object</code>
Mizar configuration

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| mizarBaseUrl | <code>string</code> |  | Used to access to MizarWidget resources |
| debug | <code>boolean</code> | <code>false</code> | Debug mode |
| isMobile | <code>boolean</code> | <code>false</code> | Mobile support |
| positionTracker | [<code>position_configuration</code>](#AbstractTracker.position_configuration) |  | Position tracker configuration |
| elevationTracker | [<code>elevation_configuration</code>](#AbstractTracker.elevation_configuration) |  | Elevation tracker configuration |
| registry | <code>Object</code> |  | Hips service registry |
| registry.hips | <code>string</code> |  | Hips Registry |

<a name="Mizar.configuration"></a>

### Mizar.configuration : [<code>inputConfiguration</code>](#Mizar.inputConfiguration)
Mizar configuration

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| mizarAPIUrl | <code>string</code> | URL of this script, used to reference shaders and CSS of Mizar API |

<a name="Mizar"></a>

## Mizar
Creates an instance of the Mizar API.

**Kind**: global class  

* [Mizar](#Mizar)
    * [new Mizar(options)](#new_Mizar_new)
    * [new Mizar(options)](#new_Mizar_new)
    * _instance_
        * [.AnimationFactory](#Mizar+AnimationFactory)
        * [.ServiceFactory](#Mizar+ServiceFactory)
        * [.ProviderFactory](#Mizar+ProviderFactory)
        * [.VERSION](#Mizar+VERSION)
        * [.ANIMATION](#Mizar+ANIMATION)
        * [.LAYER](#Mizar+LAYER)
        * [.GEOMETRY](#Mizar+GEOMETRY)
        * [.NAVIGATION](#Mizar+NAVIGATION)
        * [.CONTEXT](#Mizar+CONTEXT)
        * [.PROJECTION](#Mizar+PROJECTION)
        * [.CRS](#Mizar+CRS)
        * [.SERVICE](#Mizar+SERVICE)
        * [.UTILITY](#Mizar+UTILITY)
        * [.PROVIDER](#Mizar+PROVIDER)
        * [.AnimationFactory](#Mizar+AnimationFactory)
        * [.ServiceFactory](#Mizar+ServiceFactory)
        * [.ProviderFactory](#Mizar+ProviderFactory)
        * [.VERSION](#Mizar+VERSION)
        * [.ANIMATION](#Mizar+ANIMATION)
        * [.LAYER](#Mizar+LAYER)
        * [.GEOMETRY](#Mizar+GEOMETRY)
        * [.NAVIGATION](#Mizar+NAVIGATION)
        * [.CONTEXT](#Mizar+CONTEXT)
        * [.PROJECTION](#Mizar+PROJECTION)
        * [.CRS](#Mizar+CRS)
        * [.SERVICE](#Mizar+SERVICE)
        * [.UTILITY](#Mizar+UTILITY)
        * [.PROVIDER](#Mizar+PROVIDER)
        * [.getSkyContext()](#Mizar+getSkyContext) ⇒ <code>SkyContext</code> \| <code>null</code>
        * [.getPlanetContext()](#Mizar+getPlanetContext) ⇒ <code>PlanetContext</code> \| <code>null</code>
        * [.getActivatedContext()](#Mizar+getActivatedContext) ⇒ <code>PlanetContext</code> \| <code>SkyContext</code>
        * [.setActivatedContext(contextMode)](#Mizar+setActivatedContext)
        * [.getRenderContext()](#Mizar+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
        * [.getOptions()](#Mizar+getOptions) ⇒ [<code>parameters</code>](#Mizar.parameters)
        * [.getCrs()](#Mizar+getCrs) ⇒ [<code>Crs</code>](#Crs)
        * [.setCrs(coordinateSystem)](#Mizar+setCrs)
        * [.createContext(contextMode, options)](#Mizar+createContext)
        * [.toggleDimension()](#Mizar+toggleDimension)
        * [.toggleContext(gwLayer, options, callback)](#Mizar+toggleContext)
        * [.getSkyLayers()](#Mizar+getSkyLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getPlanetLayers()](#Mizar+getPlanetLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getLayers(mode)](#Mizar+getLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getAllLayers()](#Mizar+getAllLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getLayerByID(layerID, mode)](#Mizar+getLayerByID) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
        * [.getLayerByName(layerName, mode)](#Mizar+getLayerByName) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
        * [.addLayer(layerDescription, [layerPlanet])](#Mizar+addLayer) ⇒ <code>string</code>
        * [.removeLayer(layerID, mode)](#Mizar+removeLayer) ⇒ <code>boolean</code>
        * [.setBackgroundLayer(layerName, mode)](#Mizar+setBackgroundLayer) ⇒ <code>boolean</code>
        * [.setBackgroundLayerByID(layerID, mode)](#Mizar+setBackgroundLayerByID) ⇒ <code>boolean</code>
        * [.setBaseElevation(layerName, mode)](#Mizar+setBaseElevation) ⇒ <code>boolean</code>
        * [.searchOnLayerDescription(query, mode)](#Mizar+searchOnLayerDescription) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.searchSkyLayer(query)](#Mizar+searchSkyLayer) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.searchPlanetLayer(query)](#Mizar+searchPlanetLayer) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.registerNoStandardDataProvider(type, loadFunc, mode)](#Mizar+registerNoStandardDataProvider)
        * [.createStats(options)](#Mizar+createStats) ⇒ [<code>Stats</code>](#Stats)
        * [.render()](#Mizar+render)
        * [.dispose()](#Mizar+dispose)
        * [.destroy()](#Mizar+destroy)
        * [.getSkyContext()](#Mizar+getSkyContext) ⇒ <code>SkyContext</code> \| <code>null</code>
        * [.getPlanetContext()](#Mizar+getPlanetContext) ⇒ <code>PlanetContext</code> \| <code>null</code>
        * [.getActivatedContext()](#Mizar+getActivatedContext) ⇒ <code>PlanetContext</code> \| <code>SkyContext</code>
        * [.setActivatedContext(contextMode)](#Mizar+setActivatedContext)
        * [.getRenderContext()](#Mizar+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
        * [.getOptions()](#Mizar+getOptions) ⇒ [<code>parameters</code>](#Mizar.parameters)
        * [.getCrs()](#Mizar+getCrs) ⇒ [<code>Crs</code>](#Crs)
        * [.setCrs(coordinateSystem)](#Mizar+setCrs)
        * [.createContext(contextMode, options)](#Mizar+createContext)
        * [.toggleDimension()](#Mizar+toggleDimension)
        * [.toggleContext(gwLayer, options, callback)](#Mizar+toggleContext)
        * [.getSkyLayers()](#Mizar+getSkyLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getPlanetLayers()](#Mizar+getPlanetLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getLayers(mode)](#Mizar+getLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getAllLayers()](#Mizar+getAllLayers) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.getLayerByID(layerID, mode)](#Mizar+getLayerByID) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
        * [.getLayerByName(layerName, mode)](#Mizar+getLayerByName) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
        * [.addLayer(layerDescription, [layerPlanet])](#Mizar+addLayer) ⇒ <code>string</code>
        * [.removeLayer(layerID, mode)](#Mizar+removeLayer) ⇒ <code>boolean</code>
        * [.setBackgroundLayer(layerName, mode)](#Mizar+setBackgroundLayer) ⇒ <code>boolean</code>
        * [.setBackgroundLayerByID(layerID, mode)](#Mizar+setBackgroundLayerByID) ⇒ <code>boolean</code>
        * [.setBaseElevation(layerName, mode)](#Mizar+setBaseElevation) ⇒ <code>boolean</code>
        * [.searchOnLayerDescription(query, mode)](#Mizar+searchOnLayerDescription) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.searchSkyLayer(query)](#Mizar+searchSkyLayer) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.searchPlanetLayer(query)](#Mizar+searchPlanetLayer) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
        * [.registerNoStandardDataProvider(type, loadFunc, mode)](#Mizar+registerNoStandardDataProvider)
        * [.createStats(options)](#Mizar+createStats) ⇒ [<code>Stats</code>](#Stats)
        * [.render()](#Mizar+render)
        * [.dispose()](#Mizar+dispose)
        * [.destroy()](#Mizar+destroy)
    * _static_
        * [.inputParameters](#Mizar.inputParameters) : <code>Object</code>
        * [.parameters](#Mizar.parameters) : <code>Object</code>
        * [.inputConfiguration](#Mizar.inputConfiguration) : <code>Object</code>
        * [.configuration](#Mizar.configuration) : [<code>inputConfiguration</code>](#Mizar.inputConfiguration)
        * [.inputParameters](#Mizar.inputParameters) : <code>Object</code>
        * [.parameters](#Mizar.parameters) : <code>Object</code>
        * [.inputConfiguration](#Mizar.inputConfiguration) : <code>Object</code>
        * [.configuration](#Mizar.configuration) : [<code>inputConfiguration</code>](#Mizar.inputConfiguration)

<a name="new_Mizar_new"></a>

### new Mizar(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>inputParameters</code>](#Mizar.inputParameters) | Configuration for Mizar |

<a name="new_Mizar_new"></a>

### new Mizar(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>inputParameters</code>](#Mizar.inputParameters) | Configuration for Mizar |

<a name="Mizar+AnimationFactory"></a>

### mizar.AnimationFactory
Creates an [animation](#module_Animation.AnimationFactory)

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+ServiceFactory"></a>

### mizar.ServiceFactory
Creates a service

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+ProviderFactory"></a>

### mizar.ProviderFactory
Creates a provider

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+VERSION"></a>

### mizar.VERSION
Static variable, API version.<br/>
[SemVer](http://semver.org/) concept is used for versioning

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+ANIMATION"></a>

### mizar.ANIMATION
Static variable, supported [animation](#ANIMATION) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+LAYER"></a>

### mizar.LAYER
Static variable, supported [layer](#LAYER) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+GEOMETRY"></a>

### mizar.GEOMETRY
Static variable, supported [geometry](#GEOMETRY) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+NAVIGATION"></a>

### mizar.NAVIGATION
Static variable, supported [navigation](#NAVIGATION) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+CONTEXT"></a>

### mizar.CONTEXT
Static variable, supported [context](#CONTEXT) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+PROJECTION"></a>

### mizar.PROJECTION
Static variable, supported [projection](#PROJECTION) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+CRS"></a>

### mizar.CRS
Static variable, supported [coordinate reference system](#CRS) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+SERVICE"></a>

### mizar.SERVICE
Static variable, supported [service](#SERVICE) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+UTILITY"></a>

### mizar.UTILITY
Static variable, supported [utility](#UTILITY) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+PROVIDER"></a>

### mizar.PROVIDER
Static variable, supported [provider](#PROVIDER) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+AnimationFactory"></a>

### mizar.AnimationFactory
Creates an [animation](#module_Animation.AnimationFactory)

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+ServiceFactory"></a>

### mizar.ServiceFactory
Creates a service

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+ProviderFactory"></a>

### mizar.ProviderFactory
Creates a provider

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+VERSION"></a>

### mizar.VERSION
Static variable, API version.<br/>
[SemVer](http://semver.org/) concept is used for versioning

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+ANIMATION"></a>

### mizar.ANIMATION
Static variable, supported [animation](#ANIMATION) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+LAYER"></a>

### mizar.LAYER
Static variable, supported [layer](#LAYER) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+GEOMETRY"></a>

### mizar.GEOMETRY
Static variable, supported [geometry](#GEOMETRY) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+NAVIGATION"></a>

### mizar.NAVIGATION
Static variable, supported [navigation](#NAVIGATION) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+CONTEXT"></a>

### mizar.CONTEXT
Static variable, supported [context](#CONTEXT) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+PROJECTION"></a>

### mizar.PROJECTION
Static variable, supported [projection](#PROJECTION) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+CRS"></a>

### mizar.CRS
Static variable, supported [coordinate reference system](#CRS) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+SERVICE"></a>

### mizar.SERVICE
Static variable, supported [service](#SERVICE) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+UTILITY"></a>

### mizar.UTILITY
Static variable, supported [utility](#UTILITY) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+PROVIDER"></a>

### mizar.PROVIDER
Static variable, supported [provider](#PROVIDER) type

**Kind**: instance property of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+getSkyContext"></a>

### mizar.getSkyContext() ⇒ <code>SkyContext</code> \| <code>null</code>
Returns the sky context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+getPlanetContext"></a>

### mizar.getPlanetContext() ⇒ <code>PlanetContext</code> \| <code>null</code>
Returns the planet context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+getActivatedContext"></a>

### mizar.getActivatedContext() ⇒ <code>PlanetContext</code> \| <code>SkyContext</code>
Returns the selected context

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+setActivatedContext"></a>

### mizar.setActivatedContext(contextMode)
Selects the context as default context according to the [context mode](#CONTEXT).<br/>
Once a context is selected, methods can be applied to it.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- <code>RangeError</code> contextMode not valid - a valid contextMode is included in the list [CONTEXT](#CONTEXT)

**Emits**: <code>Mizar#mizarMode:toggle</code>  

| Param | Type | Description |
| --- | --- | --- |
| contextMode | [<code>CONTEXT</code>](#CONTEXT) | select one context among [context](#CONTEXT) |

<a name="Mizar+getRenderContext"></a>

### mizar.getRenderContext() ⇒ [<code>RenderContext</code>](#RenderContext)
Returns the rendering context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>RenderContext</code>](#RenderContext) - the rendering context  
<a name="Mizar+getOptions"></a>

### mizar.getOptions() ⇒ [<code>parameters</code>](#Mizar.parameters)
Returns the options

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>parameters</code>](#Mizar.parameters) - - Mizar's options  
<a name="Mizar+getCrs"></a>

### mizar.getCrs() ⇒ [<code>Crs</code>](#Crs)
Returns the coordinate reference system related to the selected [context](#CONTEXT)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Crs</code>](#Crs) - the coordinate reference system  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)

<a name="Mizar+setCrs"></a>

### mizar.setCrs(coordinateSystem)
Sets the coordinate reference system related to the selected [context](#CONTEXT)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)*


| Param | Type | Description |
| --- | --- | --- |
| coordinateSystem | [<code>configuration</code>](#AbstractProjection.configuration) \| [<code>azimuth_configuration</code>](#AbstractProjection.azimuth_configuration) \| [<code>mercator_configuration</code>](#AbstractProjection.mercator_configuration) | coordinate system description |

<a name="Mizar+createContext"></a>

### mizar.createContext(contextMode, options)
Creates a context according to the [context mode](#CONTEXT).<br/>
The created context is selected automatically as default context. The rendering context for the new
context is retrieved from the previous context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- <code>RangeError</code> contextMode not valid - a valid contextMode is included in the list [CONTEXT](#CONTEXT)

**Emits**: <code>Mizar#mizarMode:toggle</code>  

| Param | Type | Description |
| --- | --- | --- |
| contextMode | [<code>CONTEXT</code>](#CONTEXT) | Select on context among [context](#CONTEXT) |
| options | [<code>skyContext</code>](#AbstractContext.skyContext) \| [<code>planetContext</code>](#AbstractContext.planetContext) | Options for the context, See options.planetContext or options.skycontext configuration for [Mizar](#Mizar) |

<a name="Mizar+toggleDimension"></a>

### mizar.toggleDimension()
Switches 2D <--> 3D, only for planetary context. <br/>
When this method is used in a sky context, and exception is thrown

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- "Not implemented" - Will throw an exception for Sky mode. In this version, the sky cannot be projected in 2D

<a name="Mizar+toggleContext"></a>

### mizar.toggleContext(gwLayer, options, callback)
Switches planetary <---> sky context

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Emits**: <code>Mizar#mizarMode:toggle</code>  

| Param | Type | Description |
| --- | --- | --- |
| gwLayer | <code>PlanetLayer</code> | planet layer |
| options | [<code>planetContext</code>](#AbstractContext.planetContext) | options for the planet |
| callback | [<code>toggleContextCallback</code>](#toggleContextCallback) | Call at the end of the toggle |

<a name="Mizar+getSkyLayers"></a>

### mizar.getSkyLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the sky layers, which have been added by [addLayer](#Mizar+addLayer).

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
<a name="Mizar+getPlanetLayers"></a>

### mizar.getPlanetLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the planet layers, which have been added by [addLayer](#Mizar+addLayer)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
<a name="Mizar+getLayers"></a>

### mizar.getLayers(mode) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the layers for a specific context.<br/>
When no context is specified, the layers from the selected context are returned.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+getAllLayers"></a>

### mizar.getAllLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns all the layers regardless of the [context](#CONTEXT).

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
<a name="Mizar+getLayerByID"></a>

### mizar.getLayerByID(layerID, mode) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
Returns the layer by its ID according to the [context](#CONTEXT).<br/>
When no context is specified, the layer from the selected context is returned.<br/>
The ID is a unique layer identifier, which is returned when the layer description is [added](#Mizar+addLayer)
to Mizar

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Layer</code>](#Layer) \| <code>undefined</code> - The layer or undefined when the layer is not found  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerID |  | Layer's ID |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+getLayerByName"></a>

### mizar.getLayerByName(layerName, mode) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
Returns the layer by its name according to the [context](#CONTEXT).<br/>
When no context is specified, the layer from the selected context is returned.<br/>
<b>Note:</b> The name may not be unique. In this case, the first layer having this name is returned

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Layer</code>](#Layer) \| <code>undefined</code> - the layer or undefined when the layer is not found  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Layer's name, provided in the layer description when the layer is [added](#Mizar+addLayer) |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+addLayer"></a>

### mizar.addLayer(layerDescription, [layerPlanet]) ⇒ <code>string</code>
Adds a layer according to the selected [context](#CONTEXT).<br/>
When layerPlanet is not provided, then the layer is added to the selected context otherwise the layer
is added to the layerPlanet.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>string</code> - a unique identifier  
**See**

- [AtmosphereLayer](#module_Layer.AtmosphereLayer) : A layer to create an atmosphere on a planet.
- [BingLayer](#module_Layer.BingLayer): The Microsoft service proving a WMTS server.
- [CoordinateGridLayer](#module_Layer.CoordinateGridLayer) : A layer to create a grid on the sky
- [GeoJSONLayer](#module_Layer.GeoJsonLayer) : A layer to add a GeoJSON on the globe
- [GroundOverlayLayer](#module_Layer.GroundOverlayLayer) : A layer to draw an image overlay draped onto the terrain
- [HipsCatLayer](#module_Layer.HipsCatLayer) : A layer to draw a HIPS catalogue
- [HipsFitsLayer](#module_Layer.HipsFitsLayer) : A layer to draw an Hips Fits
- [HipsGraphicLayer](#module_Layer.HipsGraphicLayer) : A layer to draw a Hips JPEG/PNG
- [MocLayer](#module_Layer.MocLayer) : A layer to draw a multi-order-coverage index
- [OpenSearchLayer](#module_Layer.OpenSearchLayer) : A layer to draw the result from an open search service
- [OSMLayer](#module_Layer.OSMLayer) : A layer to display data coming from OpenStreetMap server
- [PlanetLayer](#module_Layer.PlanetLayer) : A layer to save all layers of a planet
- [TileWireframeLayer](#module_Layer.TileWireframeLayer) : A layer to draw a grid on the planet
- [VectorLayer](#module_Layer.VectorLayer) : A layer to draw a vector
- [WCSElevationLayer](#module_Layer.WCSElevationLayer) : A layer to draw the elevation
- [WMSElevationLayer](#module_Layer.WMSElevationLayer) : A layer to draw the elevation
- [WMSLayer](#module_Layer.WMSLayer) : A layer to draw images coming from the WMS server
- [WMTSLayer](#module_Layer.WMTSLayer) : A layer to draw predefined tiles coming from a WMTS server
- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)

**Todo**

- [ ] Bug to fix : PlanetLayer should use this function to create layer when the context changes


| Param | Type | Description |
| --- | --- | --- |
| layerDescription | <code>Object</code> | See the base properties [configuration](#AbstractLayer.configuration) and a specific layer for specific properties |
| [layerPlanet] | <code>PlanetLayer</code> | the planet with which the layer must be linked |

<a name="Mizar+removeLayer"></a>

### mizar.removeLayer(layerID, mode) ⇒ <code>boolean</code>
Removes a layer by its ID according to the [context](#CONTEXT).<br/>
When no context is specified, then the function is applied on the selected context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the layer is added otherwise False  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerID | <code>string</code> | Layer's ID |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+setBackgroundLayer"></a>

### mizar.setBackgroundLayer(layerName, mode) ⇒ <code>boolean</code>
Sets the background layer according to the selected context.<br/>
When no context is specified, then the function is applied on the selected context.<br/>
<b>Note 1:</b> The name is not a unique identifier. The first layer matching at this name is returned<br/>
<b>Note 2:</b> The layer must be [added](#Mizar+addLayer) before

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the layer is set as background otherwise False  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Layer's name, which has been provided in the layer description |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+setBackgroundLayerByID"></a>

### mizar.setBackgroundLayerByID(layerID, mode) ⇒ <code>boolean</code>
Sets the background layer by ID according to the [context](#CONTEXT).<br/>
When no context is specified, then the function is applied on the selected context.
<b>Note:</b> The layer must be [added](#Mizar+addLayer) before

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the layer is set as background otherwise False  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerID | <code>string</code> | Unique layer identifier. |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied. |

<a name="Mizar+setBaseElevation"></a>

### mizar.setBaseElevation(layerName, mode) ⇒ <code>boolean</code>
Sets the base elevation by its layer's name according to the [context](#CONTEXT).<br/>
When no context is specified, then the function is applied on the selected context.
<b>Note:</b> The layer must be [added](#Mizar+addLayer) before

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the base elevation is set otherwise false  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Name of the layer |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+searchOnLayerDescription"></a>

### mizar.searchOnLayerDescription(query, mode) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Looks through each value in the list according to the context, returning an array of all the values that match the query.<br/>
The query is performed on the name and the description of each layer.<br/>
When no context is specified, the function is applied on the selected context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query on the layer'name or description |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the query is run. |

<a name="Mizar+searchSkyLayer"></a>

### mizar.searchSkyLayer(query) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Looks through each value in the sky layers, returning an array of all the values that match the query.<br/>
The query is performed on the name and the description of each layer

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - An array of layers matching the constraint  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query on the layer'name or description |

<a name="Mizar+searchPlanetLayer"></a>

### mizar.searchPlanetLayer(query) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Looks through each value in the planets layers, returning an array of all the values that match the query.<br/>
The query is performed on the name and the description of each layer

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - An array of layers matching the constraint  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query on the layer'name or description |

<a name="Mizar+registerNoStandardDataProvider"></a>

### mizar.registerNoStandardDataProvider(type, loadFunc, mode)
Registers no standard data provider in a predefined context.<br/>
When no context is specified, the function is applied to the selected context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | data provider key |
| loadFunc | <code>function</code> | Function to convert the data |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context |

**Example** *(Registers planets on the sky)*  
```js
  var planetProvider = ProviderFactory.create(Mizar.PROVIDER.Planet);
  this.registerNoStandardDataProvider("planets", planetProvider.loadFiles);
```
<a name="Mizar+createStats"></a>

### mizar.createStats(options) ⇒ [<code>Stats</code>](#Stats)
Creates and get Stats Object

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | Configuration properties for stats. See [Stats](#Stats) for options |

<a name="Mizar+render"></a>

### mizar.render()
Renders the canvas.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+dispose"></a>

### mizar.dispose()
Disposes the Mizar's contexts (planet and sky)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+destroy"></a>

### mizar.destroy()
Destroys Mizar

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+getSkyContext"></a>

### mizar.getSkyContext() ⇒ <code>SkyContext</code> \| <code>null</code>
Returns the sky context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+getPlanetContext"></a>

### mizar.getPlanetContext() ⇒ <code>PlanetContext</code> \| <code>null</code>
Returns the planet context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+getActivatedContext"></a>

### mizar.getActivatedContext() ⇒ <code>PlanetContext</code> \| <code>SkyContext</code>
Returns the selected context

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+setActivatedContext"></a>

### mizar.setActivatedContext(contextMode)
Selects the context as default context according to the [context mode](#CONTEXT).<br/>
Once a context is selected, methods can be applied to it.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- <code>RangeError</code> contextMode not valid - a valid contextMode is included in the list [CONTEXT](#CONTEXT)

**Emits**: <code>Mizar#mizarMode:toggle</code>  

| Param | Type | Description |
| --- | --- | --- |
| contextMode | [<code>CONTEXT</code>](#CONTEXT) | select one context among [context](#CONTEXT) |

<a name="Mizar+getRenderContext"></a>

### mizar.getRenderContext() ⇒ [<code>RenderContext</code>](#RenderContext)
Returns the rendering context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>RenderContext</code>](#RenderContext) - the rendering context  
<a name="Mizar+getOptions"></a>

### mizar.getOptions() ⇒ [<code>parameters</code>](#Mizar.parameters)
Returns the options

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>parameters</code>](#Mizar.parameters) - - Mizar's options  
<a name="Mizar+getCrs"></a>

### mizar.getCrs() ⇒ [<code>Crs</code>](#Crs)
Returns the coordinate reference system related to the selected [context](#CONTEXT)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Crs</code>](#Crs) - the coordinate reference system  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)

<a name="Mizar+setCrs"></a>

### mizar.setCrs(coordinateSystem)
Sets the coordinate reference system related to the selected [context](#CONTEXT)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)*


| Param | Type | Description |
| --- | --- | --- |
| coordinateSystem | [<code>configuration</code>](#AbstractProjection.configuration) \| [<code>azimuth_configuration</code>](#AbstractProjection.azimuth_configuration) \| [<code>mercator_configuration</code>](#AbstractProjection.mercator_configuration) | coordinate system description |

<a name="Mizar+createContext"></a>

### mizar.createContext(contextMode, options)
Creates a context according to the [context mode](#CONTEXT).<br/>
The created context is selected automatically as default context. The rendering context for the new
context is retrieved from the previous context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- <code>RangeError</code> contextMode not valid - a valid contextMode is included in the list [CONTEXT](#CONTEXT)

**Emits**: <code>Mizar#mizarMode:toggle</code>  

| Param | Type | Description |
| --- | --- | --- |
| contextMode | [<code>CONTEXT</code>](#CONTEXT) | Select on context among [context](#CONTEXT) |
| options | [<code>skyContext</code>](#AbstractContext.skyContext) \| [<code>planetContext</code>](#AbstractContext.planetContext) | Options for the context, See options.planetContext or options.skycontext configuration for [Mizar](#Mizar) |

<a name="Mizar+toggleDimension"></a>

### mizar.toggleDimension()
Switches 2D <--> 3D, only for planetary context. <br/>
When this method is used in a sky context, and exception is thrown

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- "Not implemented" - Will throw an exception for Sky mode. In this version, the sky cannot be projected in 2D

<a name="Mizar+toggleContext"></a>

### mizar.toggleContext(gwLayer, options, callback)
Switches planetary <---> sky context

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Emits**: <code>Mizar#mizarMode:toggle</code>  

| Param | Type | Description |
| --- | --- | --- |
| gwLayer | <code>PlanetLayer</code> | planet layer |
| options | [<code>planetContext</code>](#AbstractContext.planetContext) | options for the planet |
| callback | [<code>toggleContextCallback</code>](#toggleContextCallback) | Call at the end of the toggle |

<a name="Mizar+getSkyLayers"></a>

### mizar.getSkyLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the sky layers, which have been added by [addLayer](#Mizar+addLayer).

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
<a name="Mizar+getPlanetLayers"></a>

### mizar.getPlanetLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the planet layers, which have been added by [addLayer](#Mizar+addLayer)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
<a name="Mizar+getLayers"></a>

### mizar.getLayers(mode) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns the layers for a specific context.<br/>
When no context is specified, the layers from the selected context are returned.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+getAllLayers"></a>

### mizar.getAllLayers() ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Returns all the layers regardless of the [context](#CONTEXT).

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - the layers  
<a name="Mizar+getLayerByID"></a>

### mizar.getLayerByID(layerID, mode) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
Returns the layer by its ID according to the [context](#CONTEXT).<br/>
When no context is specified, the layer from the selected context is returned.<br/>
The ID is a unique layer identifier, which is returned when the layer description is [added](#Mizar+addLayer)
to Mizar

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Layer</code>](#Layer) \| <code>undefined</code> - The layer or undefined when the layer is not found  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerID |  | Layer's ID |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+getLayerByName"></a>

### mizar.getLayerByName(layerName, mode) ⇒ [<code>Layer</code>](#Layer) \| <code>undefined</code>
Returns the layer by its name according to the [context](#CONTEXT).<br/>
When no context is specified, the layer from the selected context is returned.<br/>
<b>Note:</b> The name may not be unique. In this case, the first layer having this name is returned

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Layer</code>](#Layer) \| <code>undefined</code> - the layer or undefined when the layer is not found  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Layer's name, provided in the layer description when the layer is [added](#Mizar+addLayer) |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+addLayer"></a>

### mizar.addLayer(layerDescription, [layerPlanet]) ⇒ <code>string</code>
Adds a layer according to the selected [context](#CONTEXT).<br/>
When layerPlanet is not provided, then the layer is added to the selected context otherwise the layer
is added to the layerPlanet.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>string</code> - a unique identifier  
**See**

- [AtmosphereLayer](#module_Layer.AtmosphereLayer) : A layer to create an atmosphere on a planet.
- [BingLayer](#module_Layer.BingLayer): The Microsoft service proving a WMTS server.
- [CoordinateGridLayer](#module_Layer.CoordinateGridLayer) : A layer to create a grid on the sky
- [GeoJSONLayer](#module_Layer.GeoJsonLayer) : A layer to add a GeoJSON on the globe
- [GroundOverlayLayer](#module_Layer.GroundOverlayLayer) : A layer to draw an image overlay draped onto the terrain
- [HipsCatLayer](#module_Layer.HipsCatLayer) : A layer to draw a HIPS catalogue
- [HipsFitsLayer](#module_Layer.HipsFitsLayer) : A layer to draw an Hips Fits
- [HipsGraphicLayer](#module_Layer.HipsGraphicLayer) : A layer to draw a Hips JPEG/PNG
- [MocLayer](#module_Layer.MocLayer) : A layer to draw a multi-order-coverage index
- [OpenSearchLayer](#module_Layer.OpenSearchLayer) : A layer to draw the result from an open search service
- [OSMLayer](#module_Layer.OSMLayer) : A layer to display data coming from OpenStreetMap server
- [PlanetLayer](#module_Layer.PlanetLayer) : A layer to save all layers of a planet
- [TileWireframeLayer](#module_Layer.TileWireframeLayer) : A layer to draw a grid on the planet
- [VectorLayer](#module_Layer.VectorLayer) : A layer to draw a vector
- [WCSElevationLayer](#module_Layer.WCSElevationLayer) : A layer to draw the elevation
- [WMSElevationLayer](#module_Layer.WMSElevationLayer) : A layer to draw the elevation
- [WMSLayer](#module_Layer.WMSLayer) : A layer to draw images coming from the WMS server
- [WMTSLayer](#module_Layer.WMTSLayer) : A layer to draw predefined tiles coming from a WMTS server
- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)

**Todo**

- [ ] Bug to fix : PlanetLayer should use this function to create layer when the context changes


| Param | Type | Description |
| --- | --- | --- |
| layerDescription | <code>Object</code> | See the base properties [configuration](#AbstractLayer.configuration) and a specific layer for specific properties |
| [layerPlanet] | <code>PlanetLayer</code> | the planet with which the layer must be linked |

<a name="Mizar+removeLayer"></a>

### mizar.removeLayer(layerID, mode) ⇒ <code>boolean</code>
Removes a layer by its ID according to the [context](#CONTEXT).<br/>
When no context is specified, then the function is applied on the selected context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the layer is added otherwise False  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerID | <code>string</code> | Layer's ID |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+setBackgroundLayer"></a>

### mizar.setBackgroundLayer(layerName, mode) ⇒ <code>boolean</code>
Sets the background layer according to the selected context.<br/>
When no context is specified, then the function is applied on the selected context.<br/>
<b>Note 1:</b> The name is not a unique identifier. The first layer matching at this name is returned<br/>
<b>Note 2:</b> The layer must be [added](#Mizar+addLayer) before

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the layer is set as background otherwise False  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Layer's name, which has been provided in the layer description |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+setBackgroundLayerByID"></a>

### mizar.setBackgroundLayerByID(layerID, mode) ⇒ <code>boolean</code>
Sets the background layer by ID according to the [context](#CONTEXT).<br/>
When no context is specified, then the function is applied on the selected context.
<b>Note:</b> The layer must be [added](#Mizar+addLayer) before

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the layer is set as background otherwise False  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerID | <code>string</code> | Unique layer identifier. |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied. |

<a name="Mizar+setBaseElevation"></a>

### mizar.setBaseElevation(layerName, mode) ⇒ <code>boolean</code>
Sets the base elevation by its layer's name according to the [context](#CONTEXT).<br/>
When no context is specified, then the function is applied on the selected context.
<b>Note:</b> The layer must be [added](#Mizar+addLayer) before

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: <code>boolean</code> - True when the base elevation is set otherwise false  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| layerName | <code>string</code> | Name of the layer |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the function is applied |

<a name="Mizar+searchOnLayerDescription"></a>

### mizar.searchOnLayerDescription(query, mode) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Looks through each value in the list according to the context, returning an array of all the values that match the query.<br/>
The query is performed on the name and the description of each layer.<br/>
When no context is specified, the function is applied on the selected context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query on the layer'name or description |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context on which the query is run. |

<a name="Mizar+searchSkyLayer"></a>

### mizar.searchSkyLayer(query) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Looks through each value in the sky layers, returning an array of all the values that match the query.<br/>
The query is performed on the name and the description of each layer

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - An array of layers matching the constraint  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query on the layer'name or description |

<a name="Mizar+searchPlanetLayer"></a>

### mizar.searchPlanetLayer(query) ⇒ [<code>Array.&lt;Layer&gt;</code>](#Layer)
Looks through each value in the planets layers, returning an array of all the values that match the query.<br/>
The query is performed on the name and the description of each layer

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Returns**: [<code>Array.&lt;Layer&gt;</code>](#Layer) - An array of layers matching the constraint  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query on the layer'name or description |

<a name="Mizar+registerNoStandardDataProvider"></a>

### mizar.registerNoStandardDataProvider(type, loadFunc, mode)
Registers no standard data provider in a predefined context.<br/>
When no context is specified, the function is applied to the selected context.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
**Throws**:

- <code>RangeError</code> Will throw an error when the mode is not part of [CONTEXT](#CONTEXT)

**See**

- [setActivatedContext](#Mizar+setActivatedContext)
- [createContext](#Mizar+createContext)


| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | data provider key |
| loadFunc | <code>function</code> | Function to convert the data |
| mode | [<code>CONTEXT</code>](#CONTEXT) \| <code>undefined</code> | Context |

**Example** *(Registers planets on the sky)*  
```js
  var planetProvider = ProviderFactory.create(Mizar.PROVIDER.Planet);
  this.registerNoStandardDataProvider("planets", planetProvider.loadFiles);
```
<a name="Mizar+createStats"></a>

### mizar.createStats(options) ⇒ [<code>Stats</code>](#Stats)
Creates and get Stats Object

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | Configuration properties for stats. See [Stats](#Stats) for options |

<a name="Mizar+render"></a>

### mizar.render()
Renders the canvas.

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+dispose"></a>

### mizar.dispose()
Disposes the Mizar's contexts (planet and sky)

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar+destroy"></a>

### mizar.destroy()
Destroys Mizar

**Kind**: instance method of [<code>Mizar</code>](#Mizar)  
<a name="Mizar.inputParameters"></a>

### Mizar.inputParameters : <code>Object</code>
Input Mizar parameters

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> \| <code>string</code> | div ID or div element |
| configuration | [<code>inputConfiguration</code>](#Mizar.inputConfiguration) | Mizar global configuration |
| skyContext | [<code>skyContext</code>](#AbstractContext.skyContext) | Sky context configuration |
| planetContext | [<code>planetContext</code>](#AbstractContext.planetContext) | Planet context configuration |

<a name="Mizar.parameters"></a>

### Mizar.parameters : <code>Object</code>
Mizar parameters

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> \| <code>string</code> | div ID or div element |
| configuration | [<code>configuration</code>](#Mizar.configuration) | Mizar global configuration |
| skyContext | [<code>skyContext</code>](#AbstractContext.skyContext) | Sky context configuration |
| planetContext | [<code>planetContext</code>](#AbstractContext.planetContext) | Planet context configuration |

<a name="Mizar.inputConfiguration"></a>

### Mizar.inputConfiguration : <code>Object</code>
Mizar configuration

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| mizarBaseUrl | <code>string</code> |  | Used to access to MizarWidget resources |
| debug | <code>boolean</code> | <code>false</code> | Debug mode |
| isMobile | <code>boolean</code> | <code>false</code> | Mobile support |
| positionTracker | [<code>position_configuration</code>](#AbstractTracker.position_configuration) |  | Position tracker configuration |
| elevationTracker | [<code>elevation_configuration</code>](#AbstractTracker.elevation_configuration) |  | Elevation tracker configuration |
| registry | <code>Object</code> |  | Hips service registry |
| registry.hips | <code>string</code> |  | Hips Registry |

<a name="Mizar.configuration"></a>

### Mizar.configuration : [<code>inputConfiguration</code>](#Mizar.inputConfiguration)
Mizar configuration

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| mizarAPIUrl | <code>string</code> | URL of this script, used to reference shaders and CSS of Mizar API |

<a name="Mizar.inputParameters"></a>

### Mizar.inputParameters : <code>Object</code>
Input Mizar parameters

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> \| <code>string</code> | div ID or div element |
| configuration | [<code>inputConfiguration</code>](#Mizar.inputConfiguration) | Mizar global configuration |
| skyContext | [<code>skyContext</code>](#AbstractContext.skyContext) | Sky context configuration |
| planetContext | [<code>planetContext</code>](#AbstractContext.planetContext) | Planet context configuration |

<a name="Mizar.parameters"></a>

### Mizar.parameters : <code>Object</code>
Mizar parameters

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> \| <code>string</code> | div ID or div element |
| configuration | [<code>configuration</code>](#Mizar.configuration) | Mizar global configuration |
| skyContext | [<code>skyContext</code>](#AbstractContext.skyContext) | Sky context configuration |
| planetContext | [<code>planetContext</code>](#AbstractContext.planetContext) | Planet context configuration |

<a name="Mizar.inputConfiguration"></a>

### Mizar.inputConfiguration : <code>Object</code>
Mizar configuration

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| mizarBaseUrl | <code>string</code> |  | Used to access to MizarWidget resources |
| debug | <code>boolean</code> | <code>false</code> | Debug mode |
| isMobile | <code>boolean</code> | <code>false</code> | Mobile support |
| positionTracker | [<code>position_configuration</code>](#AbstractTracker.position_configuration) |  | Position tracker configuration |
| elevationTracker | [<code>elevation_configuration</code>](#AbstractTracker.elevation_configuration) |  | Elevation tracker configuration |
| registry | <code>Object</code> |  | Hips service registry |
| registry.hips | <code>string</code> |  | Hips Registry |

<a name="Mizar.configuration"></a>

### Mizar.configuration : [<code>inputConfiguration</code>](#Mizar.inputConfiguration)
Mizar configuration

**Kind**: static typedef of [<code>Mizar</code>](#Mizar)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| mizarAPIUrl | <code>string</code> | URL of this script, used to reference shaders and CSS of Mizar API |

<a name="AbstractAnimation"></a>

## AbstractAnimation
AbstractAnimation is an abstract class for all animation contexts which allow
an application to create an animation of the camera around the globe.

**Kind**: global class  
**Implements**: [<code>Animation</code>](#Animation)  
**Todo**

- [ ] Describes here and link to the tutos about Animation


* [AbstractAnimation](#AbstractAnimation)
    * _instance_
        * [.getRenderContext()](#AbstractAnimation+getRenderContext)
        * [.getStatus()](#AbstractAnimation+getStatus)
        * [.start()](#AbstractAnimation+start)
        * [.pause()](#AbstractAnimation+pause)
        * [.stop()](#AbstractAnimation+stop)
    * _static_
        * [.inertia_configuration](#AbstractAnimation.inertia_configuration) : <code>Object</code>
        * [.interpolated_configuration](#AbstractAnimation.interpolated_configuration) : <code>Object</code>
        * [.path_configuration](#AbstractAnimation.path_configuration) : <code>Object</code>
        * [.segmented_configuration](#AbstractAnimation.segmented_configuration) : <code>Object</code>

<a name="AbstractAnimation+getRenderContext"></a>

### abstractAnimation.getRenderContext()
**Kind**: instance method of [<code>AbstractAnimation</code>](#AbstractAnimation)  
**Implements**: [<code>getRenderContext</code>](#Animation+getRenderContext)  
<a name="AbstractAnimation+getStatus"></a>

### abstractAnimation.getStatus()
**Kind**: instance method of [<code>AbstractAnimation</code>](#AbstractAnimation)  
**Implements**: [<code>getStatus</code>](#Animation+getStatus)  
<a name="AbstractAnimation+start"></a>

### abstractAnimation.start()
**Kind**: instance method of [<code>AbstractAnimation</code>](#AbstractAnimation)  
**Implements**: [<code>start</code>](#Animation+start)  
<a name="AbstractAnimation+pause"></a>

### abstractAnimation.pause()
**Kind**: instance method of [<code>AbstractAnimation</code>](#AbstractAnimation)  
**Implements**: [<code>pause</code>](#Animation+pause)  
<a name="AbstractAnimation+stop"></a>

### abstractAnimation.stop()
**Kind**: instance method of [<code>AbstractAnimation</code>](#AbstractAnimation)  
**Implements**: [<code>stop</code>](#Animation+stop)  
<a name="AbstractAnimation.inertia_configuration"></a>

### AbstractAnimation.inertia_configuration : <code>Object</code>
Inertia animation configuration

**Kind**: static typedef of [<code>AbstractAnimation</code>](#AbstractAnimation)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| nav | [<code>Navigation</code>](#Navigation) |  | Navigation object that applies the transformations. |
| panFactor | <code>float</code> | <code>0.95</code> | Pan Factor which is included in [0..1]. - 1 is sensible to the pan |
| zoomFactor | <code>float</code> | <code>0.50</code> | Zoom Factor which is included in [0..1]. - 1 is sensible to the zoom |
| rotateFactor | <code>float</code> | <code>0.95</code> | Rotate Factor which is included in [0..1]. - 1 is sensible to the rotation |

<a name="AbstractAnimation.interpolated_configuration"></a>

### AbstractAnimation.interpolated_configuration : <code>Object</code>
Interpolated animation configuration

**Kind**: static typedef of [<code>AbstractAnimation</code>](#AbstractAnimation)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| startValue | <code>float</code> | Starting point of the interpolation. |
| endValue | <code>float</code> | Ending point of the interpolation. |
| duration | <code>float</code> | Duration of the animation in seconds |
| interpolationFunction- | <code>function</code> | Interpolation function |
| setFunction | <code>function</code> | Setter of the Interpolation function |

<a name="AbstractAnimation.path_configuration"></a>

### AbstractAnimation.path_configuration : <code>Object</code>
Path animation configuration

**Kind**: static typedef of [<code>AbstractAnimation</code>](#AbstractAnimation)  

| Param | Type | Description |
| --- | --- | --- |
| coords | <code>Array.&lt;Array.&lt;float&gt;&gt;</code> | The path coordinates |
| speed | <code>float</code> | The speed value |
| setter | <code>function</code> | the function used to set the value |
| globe | [<code>Globe</code>](#Globe) | the globe to clamp path animations on the terrain |

<a name="AbstractAnimation.segmented_configuration"></a>

### AbstractAnimation.segmented_configuration : <code>Object</code>
Segmented animation configuration

**Kind**: static typedef of [<code>AbstractAnimation</code>](#AbstractAnimation)  

| Param | Type | Description |
| --- | --- | --- |
| duration | <code>float</code> | duration of the animation |
| valueSetter | <code>Object</code> | the function used to set the value. |

<a name="AbstractContext"></a>

## AbstractContext
The active context object can normally be obtained from the [ContextManager](module:Context.ContextManager)
class of the Mizar instance.<br/>
A context is the main webGL object that contains its own coordinate reference system,
its own data, its own navigation and its own GUI.<br/>
Client implementations should not normally instantiate this class directly.

**Kind**: global class  
**Implements**: [<code>Context</code>](#Context)  

* [AbstractContext](#AbstractContext)
    * [new AbstractContext(mizarConfiguration, mode, ctxOptions)](#new_AbstractContext_new)
    * _instance_
        * [._fillDataProvider(layer, mizarDescription)](#AbstractContext+_fillDataProvider)
        * [.getTileManager()](#AbstractContext+getTileManager)
        * [.registerNoStandardDataProvider(type, loadFunc)](#AbstractContext+registerNoStandardDataProvider)
        * [.getContextConfiguration()](#AbstractContext+getContextConfiguration)
        * [.getMizarConfiguration()](#AbstractContext+getMizarConfiguration)
        * [.getLonLatFromPixel()](#AbstractContext+getLonLatFromPixel)
        * [.getPixelFromLonLat()](#AbstractContext+getPixelFromLonLat)
        * [.getElevation()](#AbstractContext+getElevation)
        * [.getPositionTracker()](#AbstractContext+getPositionTracker)
        * [.getElevationTracker()](#AbstractContext+getElevationTracker)
        * [.getLayers()](#AbstractContext+getLayers)
        * [.getLayerByID()](#AbstractContext+getLayerByID)
        * [.getLayerByName()](#AbstractContext+getLayerByName)
        * [.addLayer()](#AbstractContext+addLayer)
        * [.removeLayer()](#AbstractContext+removeLayer)
        * [.removeAllLayers()](#AbstractContext+removeAllLayers)
        * [.addDraw()](#AbstractContext+addDraw)
        * [.removeDraw()](#AbstractContext+removeDraw)
        * [.initTouchNavigation(options)](#AbstractContext+initTouchNavigation)
        * [.refresh()](#AbstractContext+refresh)
        * [.initCanvas(canvas)](#AbstractContext+initCanvas)
        * [.iniGlobeEvents(globe)](#AbstractContext+iniGlobeEvents)
        * [.show()](#AbstractContext+show)
        * [.showComponents()](#AbstractContext+showComponents)
        * [.hideComponents()](#AbstractContext+hideComponents)
        * [.hide()](#AbstractContext+hide)
        * [.setComponentVisibility()](#AbstractContext+setComponentVisibility)
        * [.showAdditionalLayers()](#AbstractContext+showAdditionalLayers)
        * [.hideAdditionalLayers()](#AbstractContext+hideAdditionalLayers)
        * [.setBackgroundLayer()](#AbstractContext+setBackgroundLayer)
        * [.setBackgroundLayerByID()](#AbstractContext+setBackgroundLayerByID)
        * [.getAdditionalLayers()](#AbstractContext+getAdditionalLayers)
        * [.getRenderContext()](#AbstractContext+getRenderContext)
        * *[.disbable()](#AbstractContext+disbable)*
        * *[.enable()](#AbstractContext+enable)*
        * *[.setCompassVisible()](#AbstractContext+setCompassVisible)*
        * [.getMode()](#AbstractContext+getMode)
        * *[.setCoordinateSystem()](#AbstractContext+setCoordinateSystem)*
        * [.getNavigation()](#AbstractContext+getNavigation)
        * [.getCoordinateSystem()](#AbstractContext+getCoordinateSystem)
        * [.addAnimation()](#AbstractContext+addAnimation)
        * [.removeAnimation()](#AbstractContext+removeAnimation)
        * [.render()](#AbstractContext+render)
        * [.dispose()](#AbstractContext+dispose)
        * *[.destroy()](#AbstractContext+destroy)*
    * _static_
        * [.planetContext](#AbstractContext.planetContext) : <code>Object</code>
        * [.skyContext](#AbstractContext.skyContext) : <code>Object</code>

<a name="new_AbstractContext_new"></a>

### new AbstractContext(mizarConfiguration, mode, ctxOptions)

| Param | Type | Description |
| --- | --- | --- |
| mizarConfiguration | [<code>configuration</code>](#Mizar.configuration) | Mizar configuration |
| mode | [<code>CONTEXT</code>](#CONTEXT) | the type of context |
| ctxOptions | [<code>skyContext</code>](#AbstractContext.skyContext) \| [<code>planetContext</code>](#AbstractContext.planetContext) | sky or planet options |

<a name="AbstractContext+_fillDataProvider"></a>

### abstractContext._fillDataProvider(layer, mizarDescription)
Fill data-provider-type layer by features coming from data object

**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Access**: protected  

| Param | Type | Description |
| --- | --- | --- |
| layer | [<code>Layer</code>](#Layer) | layer in which data should be added. |
| mizarDescription | <code>Object</code> | See the base properties [configuration](#AbstractLayer.configuration) and a specific layer for specific properties |

<a name="AbstractContext+getTileManager"></a>

### abstractContext.getTileManager()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getTileManager</code>](#Context+getTileManager)  
<a name="AbstractContext+registerNoStandardDataProvider"></a>

### abstractContext.registerNoStandardDataProvider(type, loadFunc)
Registers no standard data provider and call them in the addLayer method.

**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | data provider key |
| loadFunc | <code>function</code> | Function |

**Example** *(Registers planets on the sky)*  
```js
  var planetProvider = ProviderFactory.create(Constants.PROVIDER.Planet);
  this.registerNoStandardDataProvider("planets", planetProvider.loadFiles);
```
<a name="AbstractContext+getContextConfiguration"></a>

### abstractContext.getContextConfiguration()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getContextConfiguration</code>](#Context+getContextConfiguration)  
<a name="AbstractContext+getMizarConfiguration"></a>

### abstractContext.getMizarConfiguration()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getMizarConfiguration</code>](#Context+getMizarConfiguration)  
<a name="AbstractContext+getLonLatFromPixel"></a>

### abstractContext.getLonLatFromPixel()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getLonLatFromPixel</code>](#Context+getLonLatFromPixel)  
<a name="AbstractContext+getPixelFromLonLat"></a>

### abstractContext.getPixelFromLonLat()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getPixelFromLonLat</code>](#Context+getPixelFromLonLat)  
<a name="AbstractContext+getElevation"></a>

### abstractContext.getElevation()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getElevation</code>](#Context+getElevation)  
<a name="AbstractContext+getPositionTracker"></a>

### abstractContext.getPositionTracker()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getPositionTracker</code>](#Context+getPositionTracker)  
<a name="AbstractContext+getElevationTracker"></a>

### abstractContext.getElevationTracker()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getElevationTracker</code>](#Context+getElevationTracker)  
<a name="AbstractContext+getLayers"></a>

### abstractContext.getLayers()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getLayers</code>](#Context+getLayers)  
<a name="AbstractContext+getLayerByID"></a>

### abstractContext.getLayerByID()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getLayerByID</code>](#Context+getLayerByID)  
<a name="AbstractContext+getLayerByName"></a>

### abstractContext.getLayerByName()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getLayerByName</code>](#Context+getLayerByName)  
<a name="AbstractContext+addLayer"></a>

### abstractContext.addLayer()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>addLayer</code>](#Context+addLayer)  
<a name="AbstractContext+removeLayer"></a>

### abstractContext.removeLayer()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>removeLayer</code>](#Context+removeLayer)  
<a name="AbstractContext+removeAllLayers"></a>

### abstractContext.removeAllLayers()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>removeAllLayers</code>](#Context+removeAllLayers)  
<a name="AbstractContext+addDraw"></a>

### abstractContext.addDraw()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>addDraw</code>](#Context+addDraw)  
<a name="AbstractContext+removeDraw"></a>

### abstractContext.removeDraw()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>removeDraw</code>](#Context+removeDraw)  
<a name="AbstractContext+initTouchNavigation"></a>

### abstractContext.initTouchNavigation(options)
Initializes the touch navigation handler.

**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | to add touch navigation |
| options.navigation | [<code>Navigation</code>](#Navigation) | Navigation object |

<a name="AbstractContext+refresh"></a>

### abstractContext.refresh()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>refresh</code>](#Context+refresh)  
<a name="AbstractContext+initCanvas"></a>

### abstractContext.initCanvas(canvas)
Initialization of the canvas element.
When no canvas element is provided, sets to full screen.

**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  

| Param | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> | Canvas object |
| canvas.parentElement | <code>Object</code> | HTML object |

<a name="AbstractContext+iniGlobeEvents"></a>

### abstractContext.iniGlobeEvents(globe)
Initializes the planet or sky events.

**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | Planet or Sky object |

<a name="AbstractContext+show"></a>

### abstractContext.show()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>show</code>](#Context+show)  
<a name="AbstractContext+showComponents"></a>

### abstractContext.showComponents()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>showComponents</code>](#Context+showComponents)  
<a name="AbstractContext+hideComponents"></a>

### abstractContext.hideComponents()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>hideComponents</code>](#Context+hideComponents)  
<a name="AbstractContext+hide"></a>

### abstractContext.hide()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>hide</code>](#Context+hide)  
<a name="AbstractContext+setComponentVisibility"></a>

### abstractContext.setComponentVisibility()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>setComponentVisibility</code>](#Context+setComponentVisibility)  
<a name="AbstractContext+showAdditionalLayers"></a>

### abstractContext.showAdditionalLayers()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>showAdditionalLayers</code>](#Context+showAdditionalLayers)  
<a name="AbstractContext+hideAdditionalLayers"></a>

### abstractContext.hideAdditionalLayers()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>hideAdditionalLayers</code>](#Context+hideAdditionalLayers)  
<a name="AbstractContext+setBackgroundLayer"></a>

### abstractContext.setBackgroundLayer()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>setBackgroundLayer</code>](#Context+setBackgroundLayer)  
<a name="AbstractContext+setBackgroundLayerByID"></a>

### abstractContext.setBackgroundLayerByID()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>setBackgroundLayerByID</code>](#Context+setBackgroundLayerByID)  
<a name="AbstractContext+getAdditionalLayers"></a>

### abstractContext.getAdditionalLayers()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getAdditionalLayers</code>](#Context+getAdditionalLayers)  
<a name="AbstractContext+getRenderContext"></a>

### abstractContext.getRenderContext()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getRenderContext</code>](#Context+getRenderContext)  
<a name="AbstractContext+disbable"></a>

### *abstractContext.disbable()*
**Kind**: instance abstract method of [<code>AbstractContext</code>](#AbstractContext)  
<a name="AbstractContext+enable"></a>

### *abstractContext.enable()*
**Kind**: instance abstract method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>enable</code>](#Context+enable)  
<a name="AbstractContext+setCompassVisible"></a>

### *abstractContext.setCompassVisible()*
**Kind**: instance abstract method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>setCompassVisible</code>](#Context+setCompassVisible)  
<a name="AbstractContext+getMode"></a>

### abstractContext.getMode()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getMode</code>](#Context+getMode)  
<a name="AbstractContext+setCoordinateSystem"></a>

### *abstractContext.setCoordinateSystem()*
**Kind**: instance abstract method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>setCoordinateSystem</code>](#Context+setCoordinateSystem)  
<a name="AbstractContext+getNavigation"></a>

### abstractContext.getNavigation()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getNavigation</code>](#Context+getNavigation)  
<a name="AbstractContext+getCoordinateSystem"></a>

### abstractContext.getCoordinateSystem()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>getCoordinateSystem</code>](#Context+getCoordinateSystem)  
<a name="AbstractContext+addAnimation"></a>

### abstractContext.addAnimation()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>addAnimation</code>](#Context+addAnimation)  
<a name="AbstractContext+removeAnimation"></a>

### abstractContext.removeAnimation()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>removeAnimation</code>](#Context+removeAnimation)  
<a name="AbstractContext+render"></a>

### abstractContext.render()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: <code>Context#render</code>  
<a name="AbstractContext+dispose"></a>

### abstractContext.dispose()
**Kind**: instance method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>dispose</code>](#Context+dispose)  
<a name="AbstractContext+destroy"></a>

### *abstractContext.destroy()*
**Kind**: instance abstract method of [<code>AbstractContext</code>](#AbstractContext)  
**Implements**: [<code>destroy</code>](#Context+destroy)  
<a name="AbstractContext.planetContext"></a>

### AbstractContext.planetContext : <code>Object</code>
Planet context configuration

**Kind**: static typedef of [<code>AbstractContext</code>](#AbstractContext)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| tileErrorTreshold | <code>float</code> | <code>3</code> |  |
| continuousRendering | <code>float</code> | <code>false</code> |  |
| renderContext | [<code>RenderContext</code>](#RenderContext) |  | Context rendering |
| coordinateSystem | [<code>configuration</code>](#AbstractProjection.configuration) \| [<code>azimuth_configuration</code>](#AbstractProjection.azimuth_configuration) \| [<code>mercator_configuration</code>](#AbstractProjection.mercator_configuration) |  | CRS configuration |
| planetLayer | <code>PlanetLayer</code> |  | planetLayer |
| navigation | [<code>planet_configuration</code>](#AbstractNavigation.planet_configuration) \| [<code>flat_configuration</code>](#AbstractNavigation.flat_configuration) |  | navigation configuration |

<a name="AbstractContext.skyContext"></a>

### AbstractContext.skyContext : <code>Object</code>
sky context configuration

**Kind**: static typedef of [<code>AbstractContext</code>](#AbstractContext)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| tileErrorTreshold | <code>float</code> | <code>1.5</code> |  |
| continuousRendering | <code>float</code> | <code>true</code> |  |
| radius | <code>float</code> | <code>10.0</code> | Vector distance of the sky |
| minFar | <code>int</code> | <code>15</code> |  |
| coordinateSystem | [<code>configuration</code>](#AbstractProjection.configuration) \| [<code>azimuth_configuration</code>](#AbstractProjection.azimuth_configuration) \| [<code>mercator_configuration</code>](#AbstractProjection.mercator_configuration) |  | CRS configuration |
| renderContext | [<code>RenderContext</code>](#RenderContext) |  | Context rendering |
| navigation | [<code>astro_configuration</code>](#AbstractNavigation.astro_configuration) |  | navigation configuration |
| compass | <code>string</code> | <code>&quot;\&quot;compassDiv\&quot;&quot;</code> | div element where compass is displayed |

<a name="AbstractCrs"></a>

## AbstractCrs
Creates an coordinate reference system for a globe and data.

A coordinate reference system is a coordinate system that is related to an object
by a [geodetic datum](Geoide).

A coordinate system is a set of mathematical rules for specifying how coordinates are to be assigned to points

**Kind**: global class  
**Implements**: [<code>Crs</code>](#Crs)  

* [AbstractCrs](#AbstractCrs)
    * [new AbstractCrs(options)](#new_AbstractCrs_new)
    * _instance_
        * [.isFlat()](#AbstractCrs+isFlat)
        * [.getVerticalAt3D()](#AbstractCrs+getVerticalAt3D)
        * [.fromGeoTo3D()](#AbstractCrs+fromGeoTo3D)
        * [.from3DToGeo()](#AbstractCrs+from3DToGeo)
        * [.getLocalTransform()](#AbstractCrs+getLocalTransform)
        * [.getLHVTransform()](#AbstractCrs+getLHVTransform)
        * [.getSideVector()](#AbstractCrs+getSideVector)
        * [.getFrontVector()](#AbstractCrs+getFrontVector)
        * [.getUpVector()](#AbstractCrs+getUpVector)
        * *[.formatCoordinates()](#AbstractCrs+formatCoordinates)*
        * [.getGeoide()](#AbstractCrs+getGeoide)
        * [.getGeoideName()](#AbstractCrs+getGeoideName)
        * [.getType()](#AbstractCrs+getType)
        * [.getElevation()](#AbstractCrs+getElevation)
        * [.getWorldFrom3D()](#AbstractCrs+getWorldFrom3D)
        * [.get3DFromWorld()](#AbstractCrs+get3DFromWorld)
        * [.get3DFromWorldInCrs()](#AbstractCrs+get3DFromWorldInCrs)
        * [.getSexagesimalFromDeg()](#AbstractCrs+getSexagesimalFromDeg)
        * [.getDecimalDegFromSexagesimal()](#AbstractCrs+getDecimalDegFromSexagesimal)
        * [.convert()](#AbstractCrs+convert)
        * [.fromDegreesToHMS()](#AbstractCrs+fromDegreesToHMS)
        * [.fromDegreesToDMS()](#AbstractCrs+fromDegreesToDMS)
        * [._setupPosBeforeTrans()](#AbstractCrs+_setupPosBeforeTrans)
        * [._setupPosAfterTrans()](#AbstractCrs+_setupPosAfterTrans)
        * [.getGeoBound()](#AbstractCrs+getGeoBound)
    * _static_
        * [.configuration](#AbstractCrs.configuration) : [<code>geoide_configuration</code>](#AbstractCrs.geoide_configuration)
        * [.crsFactory](#AbstractCrs.crsFactory) : [<code>configuration</code>](#AbstractProjection.configuration) \| [<code>azimuth_configuration</code>](#AbstractProjection.azimuth_configuration) \| [<code>mercator_configuration</code>](#AbstractProjection.mercator_configuration)
        * [.geoide_configuration](#AbstractCrs.geoide_configuration) : <code>Object</code>
        * [.configuration](#AbstractCrs.configuration) : [<code>geoide_configuration</code>](#AbstractCrs.geoide_configuration)

<a name="new_AbstractCrs_new"></a>

### new AbstractCrs(options)
**Throws**:

- <code>ReferenceError</code> Will throw when option.geoideName, options.geoBound and options.type are not defined


| Param | Type | Description |
| --- | --- | --- |
| options | [<code>configuration</code>](#AbstractCrs.configuration) | Options for the coordinate reference system. |

<a name="AbstractCrs+isFlat"></a>

### abstractCrs.isFlat()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>isFlat</code>](#Crs+isFlat)  
<a name="AbstractCrs+getVerticalAt3D"></a>

### abstractCrs.getVerticalAt3D()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getVerticalAt3D</code>](#Crs+getVerticalAt3D)  
<a name="AbstractCrs+fromGeoTo3D"></a>

### abstractCrs.fromGeoTo3D()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>fromGeoTo3D</code>](#Crs+fromGeoTo3D)  
<a name="AbstractCrs+from3DToGeo"></a>

### abstractCrs.from3DToGeo()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>from3DToGeo</code>](#Crs+from3DToGeo)  
<a name="AbstractCrs+getLocalTransform"></a>

### abstractCrs.getLocalTransform()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getLocalTransform</code>](#Crs+getLocalTransform)  
<a name="AbstractCrs+getLHVTransform"></a>

### abstractCrs.getLHVTransform()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getLHVTransform</code>](#Crs+getLHVTransform)  
<a name="AbstractCrs+getSideVector"></a>

### abstractCrs.getSideVector()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getSideVector</code>](#Crs+getSideVector)  
<a name="AbstractCrs+getFrontVector"></a>

### abstractCrs.getFrontVector()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getFrontVector</code>](#Crs+getFrontVector)  
<a name="AbstractCrs+getUpVector"></a>

### abstractCrs.getUpVector()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getUpVector</code>](#Crs+getUpVector)  
<a name="AbstractCrs+formatCoordinates"></a>

### *abstractCrs.formatCoordinates()*
**Kind**: instance abstract method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>formatCoordinates</code>](#Crs+formatCoordinates)  
<a name="AbstractCrs+getGeoide"></a>

### abstractCrs.getGeoide()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getGeoide</code>](#Crs+getGeoide)  
<a name="AbstractCrs+getGeoideName"></a>

### abstractCrs.getGeoideName()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getGeoideName</code>](#Crs+getGeoideName)  
<a name="AbstractCrs+getType"></a>

### abstractCrs.getType()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getType</code>](#Crs+getType)  
<a name="AbstractCrs+getElevation"></a>

### abstractCrs.getElevation()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getElevation</code>](#Crs+getElevation)  
<a name="AbstractCrs+getWorldFrom3D"></a>

### abstractCrs.getWorldFrom3D()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getWorldFrom3D</code>](#Crs+getWorldFrom3D)  
<a name="AbstractCrs+get3DFromWorld"></a>

### abstractCrs.get3DFromWorld()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>get3DFromWorld</code>](#Crs+get3DFromWorld)  
<a name="AbstractCrs+get3DFromWorldInCrs"></a>

### abstractCrs.get3DFromWorldInCrs()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>get3DFromWorldInCrs</code>](#Crs+get3DFromWorldInCrs)  
<a name="AbstractCrs+getSexagesimalFromDeg"></a>

### abstractCrs.getSexagesimalFromDeg()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getSexagesimalFromDeg</code>](#Crs+getSexagesimalFromDeg)  
<a name="AbstractCrs+getDecimalDegFromSexagesimal"></a>

### abstractCrs.getDecimalDegFromSexagesimal()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getDecimalDegFromSexagesimal</code>](#Crs+getDecimalDegFromSexagesimal)  
<a name="AbstractCrs+convert"></a>

### abstractCrs.convert()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>convert</code>](#Crs+convert)  
<a name="AbstractCrs+fromDegreesToHMS"></a>

### abstractCrs.fromDegreesToHMS()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>fromDegreesToHMS</code>](#Crs+fromDegreesToHMS)  
<a name="AbstractCrs+fromDegreesToDMS"></a>

### abstractCrs.fromDegreesToDMS()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>fromDegreesToDMS</code>](#Crs+fromDegreesToDMS)  
<a name="AbstractCrs+_setupPosBeforeTrans"></a>

### abstractCrs._setupPosBeforeTrans()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>_setupPosBeforeTrans</code>](#Crs+_setupPosBeforeTrans)  
**Bastract**:   
<a name="AbstractCrs+_setupPosAfterTrans"></a>

### abstractCrs._setupPosAfterTrans()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>_setupPosAfterTrans</code>](#Crs+_setupPosAfterTrans)  
**Bastract**:   
<a name="AbstractCrs+getGeoBound"></a>

### abstractCrs.getGeoBound()
**Kind**: instance method of [<code>AbstractCrs</code>](#AbstractCrs)  
**Implements**: [<code>getGeoBound</code>](#Crs+getGeoBound)  
<a name="AbstractCrs.configuration"></a>

### AbstractCrs.configuration : [<code>geoide_configuration</code>](#AbstractCrs.geoide_configuration)
Abstract coordinate reference system configuration

**Kind**: static typedef of [<code>AbstractCrs</code>](#AbstractCrs)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| geoideName | [<code>CRS</code>](#CRS) | name of the coordinate reference system |
| type | [<code>CONTEXT</code>](#CONTEXT) | Type of the CRS |
| geoBound | [<code>GeoBound</code>](#GeoBound) | Geographical bounding box |

<a name="AbstractCrs.crsFactory"></a>

### AbstractCrs.crsFactory : [<code>configuration</code>](#AbstractProjection.configuration) \| [<code>azimuth_configuration</code>](#AbstractProjection.azimuth_configuration) \| [<code>mercator_configuration</code>](#AbstractProjection.mercator_configuration)
Data model to create a coordinate reference system through the factory

**Kind**: static typedef of [<code>AbstractCrs</code>](#AbstractCrs)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| options.geoideName | [<code>CRS</code>](#CRS) | name of the geoide |

<a name="AbstractCrs.geoide_configuration"></a>

### AbstractCrs.geoide_configuration : <code>Object</code>
Geoide configuration

**Kind**: static typedef of [<code>AbstractCrs</code>](#AbstractCrs)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| radius | <code>float</code> | internal radius in vector length |
| realPlanetRadius | <code>float</code> | real planet radius in meter |

<a name="AbstractCrs.configuration"></a>

### AbstractCrs.configuration : [<code>geoide_configuration</code>](#AbstractCrs.geoide_configuration)
ProjectedCrs configuration

**Kind**: static typedef of [<code>AbstractCrs</code>](#AbstractCrs)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| geoideName | [<code>CRS</code>](#CRS) | name of the coordinate reference system |
| type | [<code>CONTEXT</code>](#CONTEXT) | Type of the CRS |
| geoBound | [<code>GeoBound</code>](#GeoBound) | Geographical bounding box |

<a name="AbstractGlobe"></a>

## AbstractGlobe
Creates a sky or a planet with it own coordinate reference system and renders the globe.
According to its coordinate reference system, the globe can be projected on a map.<br/>
Client implementations should not normally instantiate this class directly.

**Kind**: global class  
**Implements**: [<code>Globe</code>](#Globe)  
**See**: [CoordinateSystemFactory](#module_Crs.CoordinateSystemFactory)  

* [AbstractGlobe](#AbstractGlobe)
    * [new AbstractGlobe(type, options)](#new_AbstractGlobe_new)
    * _instance_
        * [.getType()](#AbstractGlobe+getType)
        * [.isSky()](#AbstractGlobe+isSky)
        * [.dispose()](#AbstractGlobe+dispose)
        * [.destroy()](#AbstractGlobe+destroy)
        * [.refresh()](#AbstractGlobe+refresh)
        * *[.setBaseImagery()](#AbstractGlobe+setBaseImagery)*
        * *[.getBaseElevation()](#AbstractGlobe+getBaseElevation)*
        * [.addLayer()](#AbstractGlobe+addLayer)
        * [.removeLayer()](#AbstractGlobe+removeLayer)
        * [.addAnimation()](#AbstractGlobe+addAnimation)
        * [.removeAnimation()](#AbstractGlobe+removeAnimation)
        * *[.getElevation()](#AbstractGlobe+getElevation)*
        * [.getViewportGeoBound()](#AbstractGlobe+getViewportGeoBound)
        * [.getLonLatFromPixel()](#AbstractGlobe+getLonLatFromPixel)
        * [.getPixelFromLonLat()](#AbstractGlobe+getPixelFromLonLat)
        * *[.render()](#AbstractGlobe+render)*
        * [.setCoordinateSystem()](#AbstractGlobe+setCoordinateSystem)
        * [.getCoordinateSystem()](#AbstractGlobe+getCoordinateSystem)
        * [.getRenderStats()](#AbstractGlobe+getRenderStats)
        * [.getRenderContext()](#AbstractGlobe+getRenderContext)
        * [.setRenderContext()](#AbstractGlobe+setRenderContext)
        * [.getTileManager()](#AbstractGlobe+getTileManager)
        * [.isEnabled()](#AbstractGlobe+isEnabled)
    * _static_
        * [.dm_planet](#AbstractGlobe.dm_planet) : <code>Object</code>
        * [.dm_sky](#AbstractGlobe.dm_sky) : <code>Object</code>
        * [.configuration](#AbstractGlobe.configuration) : <code>Object</code>

<a name="new_AbstractGlobe_new"></a>

### new AbstractGlobe(type, options)
**Throws**:

- <code>ReferenceError</code> Will throw an error when the options.coordinateSystem is not defined.
- <code>RangeError</code> Will throw an error when options.coordinateSystem.geoideName  is not part of [CRS](#CRS)
- <code>RangeError</code> Will throw an error when options.coordinateSystem.projectionName is not part of [PROJECTION](#PROJECTION) when it is defined


| Param | Type | Description |
| --- | --- | --- |
| type | [<code>GLOBE</code>](#GLOBE) | Type of the globe. |
| options | [<code>configuration</code>](#AbstractGlobe.configuration) | Options for globe creation. |

<a name="AbstractGlobe+getType"></a>

### abstractGlobe.getType()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>getType</code>](#Globe+getType)  
<a name="AbstractGlobe+isSky"></a>

### abstractGlobe.isSky()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>isSky</code>](#Globe+isSky)  
<a name="AbstractGlobe+dispose"></a>

### abstractGlobe.dispose()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>dispose</code>](#Globe+dispose)  
<a name="AbstractGlobe+destroy"></a>

### abstractGlobe.destroy()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>destroy</code>](#Globe+destroy)  
<a name="AbstractGlobe+refresh"></a>

### abstractGlobe.refresh()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>refresh</code>](#Globe+refresh)  
<a name="AbstractGlobe+setBaseImagery"></a>

### *abstractGlobe.setBaseImagery()*
**Kind**: instance abstract method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>setBaseImagery</code>](#Globe+setBaseImagery)  
<a name="AbstractGlobe+getBaseElevation"></a>

### *abstractGlobe.getBaseElevation()*
**Kind**: instance abstract method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>getBaseElevation</code>](#Globe+getBaseElevation)  
<a name="AbstractGlobe+addLayer"></a>

### abstractGlobe.addLayer()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>addLayer</code>](#Globe+addLayer)  
<a name="AbstractGlobe+removeLayer"></a>

### abstractGlobe.removeLayer()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>removeLayer</code>](#Globe+removeLayer)  
<a name="AbstractGlobe+addAnimation"></a>

### abstractGlobe.addAnimation()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>addAnimation</code>](#Globe+addAnimation)  
<a name="AbstractGlobe+removeAnimation"></a>

### abstractGlobe.removeAnimation()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>removeAnimation</code>](#Globe+removeAnimation)  
<a name="AbstractGlobe+getElevation"></a>

### *abstractGlobe.getElevation()*
**Kind**: instance abstract method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>getElevation</code>](#Globe+getElevation)  
<a name="AbstractGlobe+getViewportGeoBound"></a>

### abstractGlobe.getViewportGeoBound()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>getViewportGeoBound</code>](#Globe+getViewportGeoBound)  
<a name="AbstractGlobe+getLonLatFromPixel"></a>

### abstractGlobe.getLonLatFromPixel()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>getLonLatFromPixel</code>](#Globe+getLonLatFromPixel)  
<a name="AbstractGlobe+getPixelFromLonLat"></a>

### abstractGlobe.getPixelFromLonLat()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>getPixelFromLonLat</code>](#Globe+getPixelFromLonLat)  
<a name="AbstractGlobe+render"></a>

### *abstractGlobe.render()*
**Kind**: instance abstract method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: <code>Globe#render</code>  
**Access**: protected  
<a name="AbstractGlobe+setCoordinateSystem"></a>

### abstractGlobe.setCoordinateSystem()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>setCoordinateSystem</code>](#Globe+setCoordinateSystem)  
<a name="AbstractGlobe+getCoordinateSystem"></a>

### abstractGlobe.getCoordinateSystem()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>getCoordinateSystem</code>](#Globe+getCoordinateSystem)  
<a name="AbstractGlobe+getRenderStats"></a>

### abstractGlobe.getRenderStats()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>getRenderStats</code>](#Globe+getRenderStats)  
<a name="AbstractGlobe+getRenderContext"></a>

### abstractGlobe.getRenderContext()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>getRenderContext</code>](#Globe+getRenderContext)  
<a name="AbstractGlobe+setRenderContext"></a>

### abstractGlobe.setRenderContext()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>setRenderContext</code>](#Globe+setRenderContext)  
<a name="AbstractGlobe+getTileManager"></a>

### abstractGlobe.getTileManager()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>getTileManager</code>](#Globe+getTileManager)  
<a name="AbstractGlobe+isEnabled"></a>

### abstractGlobe.isEnabled()
**Kind**: instance method of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Implements**: [<code>isEnabled</code>](#Globe+isEnabled)  
<a name="AbstractGlobe.dm_planet"></a>

### AbstractGlobe.dm_planet : <code>Object</code>
Planet configuration data model

**Kind**: static typedef of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> | canvas object |
| tileErrorTreshold | <code>int</code> | tile error treshold |
| continuousRendering | <code>boolean</code> | continuous rendering |
| renderContext | <code>renderContext</code> \| <code>null</code> | Rendering context |
| coordinateSystem | [<code>crsFactory</code>](#AbstractCrs.crsFactory) | Coordinate reference system of the planet |
| shadersPath | <code>string</code> | = "../../shaders/" - Shaders location |
| lighting | <code>boolean</code> | = false - Lighting |
| backgroundColor | <code>Array.&lt;float&gt;</code> | = [0.0, 0.0, 0.0, 1.0] - Background color |
| minFar | <code>int</code> | = 0 |
| defaultColor | <code>Array.&lt;int&gt;</code> | = [200, 200, 200, 255] - Default color |
| renderTileWithoutTexture | <code>boolean</code> | = true |
| publishEvent | <code>function</code> | Callback |

<a name="AbstractGlobe.dm_sky"></a>

### AbstractGlobe.dm_sky : <code>Object</code>
Planet configuration data model

**Kind**: static typedef of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| canvas | <code>Object</code> | canvas object |
| tileErrorTreshold | <code>int</code> | tile error treshold |
| continuousRendering | <code>boolean</code> | continuous rendering |
| renderContext | <code>renderContext</code> | Rendering context |
| coordinateSystem | [<code>crsFactory</code>](#AbstractCrs.crsFactory) | Coordinate reference system of the planet |
| lighting | <code>boolean</code> | = false - Lighting |
| backgroundColor | <code>Array.&lt;float&gt;</code> | = [0.0, 0.0, 0.0, 1.0] - Background color |
| minFar | <code>int</code> |  |
| radius | <code>float</code> |  |
| defaultColor | <code>Array.&lt;int&gt;</code> | = [200, 200, 200, 255] - Default color |
| shadersPath | <code>string</code> | = "../../shaders/" - Shaders location |
| renderTileWithoutTexture | <code>boolean</code> | = false |
| publishEvent | <code>function</code> | Callback |

<a name="AbstractGlobe.configuration"></a>

### AbstractGlobe.configuration : <code>Object</code>
AbstractGlobe configuration

**Kind**: static typedef of [<code>AbstractGlobe</code>](#AbstractGlobe)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| options.continuousRendering | <code>boolean</code> | <code>false</code> | Options that renders the globe in continue |
| coordinateSystem | [<code>crsFactory</code>](#AbstractCrs.crsFactory) |  | coordinate system data model |
| renderContext | <code>Object</code> |  | RenderContext object. |
| shadersPath | <code>string</code> | <code>&quot;../shaders/&quot;</code> | Option for RenderContext : shader location. |
| tileErrorTreshold | <code>int</code> | <code>4</code> | Option for RenderContext : tile error |
| lighting | <code>boolean</code> | <code>false</code> | Option for RenderContext : enable/disable lighting |
| canvas | <code>Object</code> \| <code>string</code> |  | Option for RenderContext : Canvas element to insert in the globe |
| backgroundColor | <code>Array</code> | <code>[0.0, 0.0, 0.0, 1.0]</code> | Option for RenderContext : color for background |
| minFar | <code>int</code> | <code>0</code> | Option for RenderContext : When 0 , no limit on far |
| defaultColor | <code>Array</code> | <code>[200, 200, 200, 255]</code> | Option for TileManager : pixel default color |

<a name="AbstractTracker"></a>

## AbstractTracker
Abstract class for tracker (position, elevation...)

**Kind**: global class  
**Implements**: [<code>Tracker</code>](#Tracker)  

* [AbstractTracker](#AbstractTracker)
    * [new AbstractTracker(options)](#new_AbstractTracker_new)
    * _instance_
        * *[.update()](#AbstractTracker+update)*
        * *[.compute()](#AbstractTracker+compute)*
        * *[.attachTo()](#AbstractTracker+attachTo)*
        * *[.detach()](#AbstractTracker+detach)*
        * [.update(event)](#AbstractTracker+update)
        * [.compute(geoPosition)](#AbstractTracker+compute) ⇒ <code>number</code>
    * _static_
        * [.elevation_configuration](#AbstractTracker.elevation_configuration) : [<code>position_configuration</code>](#AbstractTracker.position_configuration)
        * [.position_configuration](#AbstractTracker.position_configuration) : <code>Object</code>

<a name="new_AbstractTracker_new"></a>

### new AbstractTracker(options)

| Param | Type |
| --- | --- |
| options | <code>object</code> | 

<a name="AbstractTracker+update"></a>

### *abstractTracker.update()*
**Kind**: instance abstract method of [<code>AbstractTracker</code>](#AbstractTracker)  
**Implements**: [<code>update</code>](#Tracker+update)  
<a name="AbstractTracker+compute"></a>

### *abstractTracker.compute()*
**Kind**: instance abstract method of [<code>AbstractTracker</code>](#AbstractTracker)  
**Implements**: [<code>compute</code>](#Tracker+compute)  
<a name="AbstractTracker+attachTo"></a>

### *abstractTracker.attachTo()*
**Kind**: instance abstract method of [<code>AbstractTracker</code>](#AbstractTracker)  
**Implements**: [<code>attachTo</code>](#Tracker+attachTo)  
<a name="AbstractTracker+detach"></a>

### *abstractTracker.detach()*
**Kind**: instance abstract method of [<code>AbstractTracker</code>](#AbstractTracker)  
**Implements**: [<code>detach</code>](#Tracker+detach)  
<a name="AbstractTracker+update"></a>

### abstractTracker.update(event)
Update the tracker

**Kind**: instance method of [<code>AbstractTracker</code>](#AbstractTracker)  
**Implements**: [<code>update</code>](#Tracker+update)  

| Param | Type |
| --- | --- |
| event | <code>object</code> | 

<a name="AbstractTracker+compute"></a>

### abstractTracker.compute(geoPosition) ⇒ <code>number</code>
Compute elevation from a specific point

**Kind**: instance method of [<code>AbstractTracker</code>](#AbstractTracker)  
**Implements**: [<code>compute</code>](#Tracker+compute)  
**Returns**: <code>number</code> - elevation  

| Param |
| --- |
| geoPosition | 

<a name="AbstractTracker.elevation_configuration"></a>

### AbstractTracker.elevation_configuration : [<code>position_configuration</code>](#AbstractTracker.position_configuration)
Elevation tracker configuration

**Kind**: static typedef of [<code>AbstractTracker</code>](#AbstractTracker)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| elevationLayer | [<code>Layer</code>](#Layer) | elevationLayer from planetLayer |

<a name="AbstractTracker.position_configuration"></a>

### AbstractTracker.position_configuration : <code>Object</code>
Position tracker configuration

**Kind**: static typedef of [<code>AbstractTracker</code>](#AbstractTracker)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>string</code> |  | tracker div element |
| position | <code>string</code> |  | tracker position in the GUI |
| isMobile | <code>boolean</code> | <code>false</code> | Mobile device |

<a name="ElevationTracker"></a>

## ElevationTracker ⇐ [<code>AbstractTracker</code>](#AbstractTracker)
ElevationTracker context constructor

**Kind**: global class  
**Extends**: [<code>AbstractTracker</code>](#AbstractTracker)  

* [ElevationTracker](#ElevationTracker) ⇐ [<code>AbstractTracker</code>](#AbstractTracker)
    * [new ElevationTracker(options)](#new_ElevationTracker_new)
    * *[.update()](#AbstractTracker+update)*
    * *[.compute()](#AbstractTracker+compute)*
    * *[.attachTo()](#AbstractTracker+attachTo)*
    * *[.detach()](#AbstractTracker+detach)*

<a name="new_ElevationTracker_new"></a>

### new ElevationTracker(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>elevation_configuration</code>](#AbstractTracker.elevation_configuration) | Elevation tracker configuration |

<a name="AbstractTracker+update"></a>

### *elevationTracker.update()*
**Kind**: instance abstract method of [<code>ElevationTracker</code>](#ElevationTracker)  
**Implements**: [<code>update</code>](#Tracker+update)  
**Overrides**: [<code>update</code>](#AbstractTracker+update)  
<a name="AbstractTracker+compute"></a>

### *elevationTracker.compute()*
**Kind**: instance abstract method of [<code>ElevationTracker</code>](#ElevationTracker)  
**Implements**: [<code>compute</code>](#Tracker+compute)  
**Overrides**: [<code>compute</code>](#AbstractTracker+compute)  
<a name="AbstractTracker+attachTo"></a>

### *elevationTracker.attachTo()*
**Kind**: instance abstract method of [<code>ElevationTracker</code>](#ElevationTracker)  
**Implements**: [<code>attachTo</code>](#Tracker+attachTo)  
<a name="AbstractTracker+detach"></a>

### *elevationTracker.detach()*
**Kind**: instance abstract method of [<code>ElevationTracker</code>](#ElevationTracker)  
**Implements**: [<code>detach</code>](#Tracker+detach)  
<a name="PositionTracker"></a>

## PositionTracker ⇐ [<code>AbstractTracker</code>](#AbstractTracker)
PositionTracker constructor

**Kind**: global class  
**Extends**: [<code>AbstractTracker</code>](#AbstractTracker)  

* [PositionTracker](#PositionTracker) ⇐ [<code>AbstractTracker</code>](#AbstractTracker)
    * [new PositionTracker(options)](#new_PositionTracker_new)
    * [.attachTo(globeContext)](#PositionTracker+attachTo)
    * [.detach()](#PositionTracker+detach)
    * [.update(event)](#PositionTracker+update)
    * [.compute(geoPosition)](#PositionTracker+compute) ⇒ <code>number</code>

<a name="new_PositionTracker_new"></a>

### new PositionTracker(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>position_configuration</code>](#AbstractTracker.position_configuration) | Position tracker configuration |

<a name="PositionTracker+attachTo"></a>

### positionTracker.attachTo(globeContext)
Attaches the tracker to the globe.

**Kind**: instance method of [<code>PositionTracker</code>](#PositionTracker)  
**Overrides**: [<code>attachTo</code>](#AbstractTracker+attachTo)  

| Param | Type | Description |
| --- | --- | --- |
| globeContext | [<code>Globe</code>](#Globe) | globe |

<a name="PositionTracker+detach"></a>

### positionTracker.detach()
Detaches the tracker from the globe

**Kind**: instance method of [<code>PositionTracker</code>](#PositionTracker)  
**Overrides**: [<code>detach</code>](#AbstractTracker+detach)  
<a name="PositionTracker+update"></a>

### positionTracker.update(event)
Update the tracker

**Kind**: instance method of [<code>PositionTracker</code>](#PositionTracker)  
**Overrides**: [<code>update</code>](#AbstractTracker+update)  

| Param | Type |
| --- | --- |
| event | <code>object</code> | 

<a name="PositionTracker+compute"></a>

### positionTracker.compute(geoPosition) ⇒ <code>number</code>
Compute position from a specific point

**Kind**: instance method of [<code>PositionTracker</code>](#PositionTracker)  
**Overrides**: [<code>compute</code>](#AbstractTracker+compute)  
**Returns**: <code>number</code> - coordinates  

| Param |
| --- |
| geoPosition | 

<a name="AbstractHipsLayer"></a>

## AbstractHipsLayer ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
Abstract class for HIPS

**Kind**: global class  
**Extends**: [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**See**: [Hips standard](http://www.ivoa.net/documents/HiPS/20170406/index.html)  

* [AbstractHipsLayer](#AbstractHipsLayer) ⇐ [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
    * [new AbstractHipsLayer(hipsMetadata, options)](#new_AbstractHipsLayer_new)
    * _instance_
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * _static_
        * [.configuration](#AbstractHipsLayer.configuration) : [<code>configuration</code>](#AbstractLayer.configuration)
        * [.hipsFits_configuration](#AbstractHipsLayer.hipsFits_configuration) : [<code>configuration</code>](#AbstractHipsLayer.configuration)
        * [.graphic_configuration](#AbstractHipsLayer.graphic_configuration) : [<code>configuration</code>](#AbstractHipsLayer.configuration)

<a name="new_AbstractHipsLayer_new"></a>

### new AbstractHipsLayer(hipsMetadata, options)

| Param | Type | Description |
| --- | --- | --- |
| hipsMetadata | [<code>HipsMetadata</code>](#HipsMetadata) |  |
| options | [<code>configuration</code>](#AbstractHipsLayer.configuration) | AbstractHipsLayer configuration |

<a name="AbstractLayer+getGlobe"></a>

### abstractHipsLayer.getGlobe()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

### abstractHipsLayer.getID()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

### abstractHipsLayer.getName()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

### abstractHipsLayer.getAttribution()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

### abstractHipsLayer.getCopyrightUrl()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

### abstractHipsLayer.getAck()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

### abstractHipsLayer.getIcon()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

### abstractHipsLayer.getDescription()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

### abstractHipsLayer.isVisible()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

### abstractHipsLayer.setVisible()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

### abstractHipsLayer.getOpacity()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

### abstractHipsLayer.setOpacity()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

### abstractHipsLayer.getProperties()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

### abstractHipsLayer.getType()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

### abstractHipsLayer.isPickable()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

### abstractHipsLayer.isType()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

### abstractHipsLayer.getServices()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

### abstractHipsLayer.getCoordinateSystem()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_detach"></a>

### abstractHipsLayer._detach()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

### abstractHipsLayer.getBaseURl()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

### abstractHipsLayer.getDataType()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

### abstractHipsLayer.getFormat()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

### abstractHipsLayer.isDeletable()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

### abstractHipsLayer.getColor()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

### abstractHipsLayer.getStyle()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

### abstractHipsLayer.getAvailableServices()
**Kind**: instance method of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="AbstractHipsLayer.configuration"></a>

### AbstractHipsLayer.configuration : [<code>configuration</code>](#AbstractLayer.configuration)
AbstractHipsLayer configuration

**Kind**: static typedef of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| coordinateSystem | [<code>Crs</code>](#Crs) | <code>CoordinateSystemFactory.create({geoideName: Constants.MappingCrsHips2Mizar[this.hipsMetadata.hips_frame]})</code> | Coordinate reference system |
| tilePixelSize | <code>int</code> | <code>hipsMetadata[&#x27;hips_tile_width&#x27;</code> | Tiles width in pixels |
| baseLevel | <code>int</code> | <code>2</code> | min HiPS order |
| tiling | [<code>HEALPixTiling</code>](#HEALPixTiling) | <code>new HEALPixTiling(options.baseLevel, {coordinateSystem: options.coordinateSystem})</code> | Tiling |
| numberOfLevels | <code>int</code> | <code>hipsMetadata[&#x27;hips_order&#x27;]</code> | Deepest order min |
| name | <code>string</code> | <code>&quot;hipsMetadata[&#x27;obs_title&#x27;]&quot;</code> | Data set title |
| attribution | <code>string</code> | <code>&quot;&lt;a href=\\\&quot;\&quot; + this.hipsMetadata[&#x27;obs_copyright_url&#x27;] + \&quot;\\\&quot; target=\\\&quot;_blank\\\&quot;&gt;\&quot; + this.hipsMetadata[&#x27;obs_copyright&#x27;] + \&quot;&lt;/a&gt;\&quot;&quot;</code> | URL to a copyright mention |
| ack | <code>string</code> | <code>&quot;hipsMetadata[&#x27;obs_ack&#x27;]&quot;</code> | Acknowledgment mention |
| icon | <code>string</code> | <code>&quot;\&quot;\&quot;&quot;</code> | icon used as metadata representation on the map |
| description | <code>string</code> | <code>&quot;hipsMetadata[&#x27;obs_description&#x27;]&quot;</code> | Data set description |
| visible | <code>boolean</code> | <code>false</code> | visibility by default on the map |
| properties | <code>Object</code> |  | other metadata |
| properties.initialRa | <code>float</code> |  | Initial RA |
| properties.initialDec | <code>float</code> |  | Initial DEC |
| properties.initialFov | <code>float</code> |  | Initial field of view |
| properties.mocCoverage | <code>float</code> |  | Sky fraction coverage |
| pickable | <code>boolean</code> | <code>false</code> | Pickable layer |
| availableServices | <code>Array</code> | <code>{}</code> | List of services related to the layer |
| format | <code>Array</code> | <code>hipsMetadata[&#x27;hips_tile_format&#x27;]</code> | List of available tile formats |
| baseUrl | <code>string</code> | <code>&quot;hipsMetadata[&#x27;hips_service_url&#x27;]&quot;</code> | Endpoint service |
| category | <code>string</code> | <code>&quot;Image&quot;</code> | Default category |
| background | <code>boolean</code> |  | Tell if the layer is set as background |

<a name="AbstractHipsLayer.hipsFits_configuration"></a>

### AbstractHipsLayer.hipsFits_configuration : [<code>configuration</code>](#AbstractHipsLayer.configuration)
HipsFits configuration

**Kind**: static typedef of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| onready | <code>function</code> | Callback function |

<a name="AbstractHipsLayer.graphic_configuration"></a>

### AbstractHipsLayer.graphic_configuration : [<code>configuration</code>](#AbstractHipsLayer.configuration)
HipsFits configuration

**Kind**: static typedef of [<code>AbstractHipsLayer</code>](#AbstractHipsLayer)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| onready | <code>function</code> | Callback function |

<a name="AbstractLayer"></a>

## AbstractLayer ⇐ [<code>Event</code>](#Event)
Abstract class for creating layer.

**Kind**: global class  
**Extends**: [<code>Event</code>](#Event)  
**Implements**: [<code>Layer</code>](#Layer)  

* [AbstractLayer](#AbstractLayer) ⇐ [<code>Event</code>](#Event)
    * [new AbstractLayer(type, options)](#new_AbstractLayer_new)
    * _instance_
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._attach()](#AbstractLayer+_attach)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * _static_
        * [.configuration](#AbstractLayer.configuration) : <code>Object</code>
        * [.atmosphere_configuration](#AbstractLayer.atmosphere_configuration) : [<code>configuration</code>](#AbstractLayer.configuration)
        * [.coordinateGrid_configuration](#AbstractLayer.coordinateGrid_configuration) : [<code>configuration</code>](#AbstractLayer.configuration)
        * [.geojson_configuration](#AbstractLayer.geojson_configuration) : [<code>configuration</code>](#AbstractLayer.configuration)
        * [.groundOverlay_configuration](#AbstractLayer.groundOverlay_configuration) : [<code>configuration</code>](#AbstractLayer.configuration)
        * [.hipsCat_configuration](#AbstractLayer.hipsCat_configuration) : [<code>configuration</code>](#AbstractLayer.configuration)
        * [.moc_configuration](#AbstractLayer.moc_configuration) : [<code>configuration</code>](#AbstractLayer.configuration)
        * [.tileWireFrame_configuration](#AbstractLayer.tileWireFrame_configuration) : [<code>configuration</code>](#AbstractLayer.configuration)
        * [.vector_configuration](#AbstractLayer.vector_configuration) : [<code>configuration</code>](#AbstractLayer.configuration)

<a name="new_AbstractLayer_new"></a>

### new AbstractLayer(type, options)

| Param | Type | Description |
| --- | --- | --- |
| type | [<code>LAYER</code>](#LAYER) | layer type |
| options | [<code>configuration</code>](#AbstractLayer.configuration) | Layer Configuration |

<a name="AbstractLayer+getGlobe"></a>

### abstractLayer.getGlobe()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

### abstractLayer.getID()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

### abstractLayer.getName()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

### abstractLayer.getAttribution()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

### abstractLayer.getCopyrightUrl()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

### abstractLayer.getAck()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

### abstractLayer.getIcon()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

### abstractLayer.getDescription()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

### abstractLayer.isVisible()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

### abstractLayer.setVisible()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

### abstractLayer.getOpacity()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

### abstractLayer.setOpacity()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

### abstractLayer.getProperties()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

### abstractLayer.getType()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

### abstractLayer.isPickable()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

### abstractLayer.isType()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

### abstractLayer.getServices()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

### abstractLayer.getCoordinateSystem()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_attach"></a>

### abstractLayer._attach()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>_attach</code>](#Layer+_attach)  
<a name="AbstractLayer+_detach"></a>

### abstractLayer._detach()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

### abstractLayer.getBaseURl()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

### abstractLayer.getDataType()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

### abstractLayer.getFormat()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

### abstractLayer.isDeletable()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

### abstractLayer.getColor()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

### abstractLayer.getStyle()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

### abstractLayer.getAvailableServices()
**Kind**: instance method of [<code>AbstractLayer</code>](#AbstractLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="AbstractLayer.configuration"></a>

### AbstractLayer.configuration : <code>Object</code>
AbstactLayer configuration

**Kind**: static typedef of [<code>AbstractLayer</code>](#AbstractLayer)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| coordinateSystem | [<code>Crs</code>](#Crs) |  |  |
| [format] | <code>string</code> | <code>&quot;\&quot;\&quot;&quot;</code> |  |
| [baseUrl] | <code>string</code> | <code>&quot;\&quot;\&quot;&quot;</code> |  |
| [deletable] | <code>boolean</code> | <code>&quot;&quot;</code> |  |
| [color] | <code>Array</code> | <code>a random color</code> |  |
| [opacity] | <code>float</code> | <code>1.0</code> | An opacity value |
| [style] | [<code>FeatureStyle</code>](#FeatureStyle) |  |  |
| availableServices | <code>Array</code> | <code>[]}</code> |  |
| callback | [<code>layerCallback</code>](#layerCallback) |  | A callback that transfoms data. |

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| name | <code>String</code> | <code>&quot;&quot;</code> | Layer name |
| attribution | <code>String</code> | <code>&quot;&quot;</code> | Attribution |
| copyrightUrl | <code>String</code> | <code>&quot;&quot;</code> | Copyright URL |
| ack | <code>String</code> | <code>&quot;&quot;</code> | ack |
| icon | <code>String</code> | <code>a default image</code> | An icon to represent the layer |
| description | <code>String</code> | <code>&quot;&quot;</code> | A description |
| visible | <code>boolean</code> | <code>true</code> | A boolean flag to display the layer |
| properties | <code>Object</code> | <code>{}</code> | properties |
| pickable | <code>boolean</code> | <code>false</code> | Sets to true to make the layer pickable |
| service | <code>boolean</code> | <code>[]</code> | List of services related to the layer |
| dataType | [<code>GEOMETRY</code>](#GEOMETRY) |  | the data type for vector layers |
| background |  |  |  |
| category |  |  |  |

<a name="AbstractLayer.atmosphere_configuration"></a>

### AbstractLayer.atmosphere_configuration : [<code>configuration</code>](#AbstractLayer.configuration)
Atmosphere layer configuration

**Kind**: static typedef of [<code>AbstractLayer</code>](#AbstractLayer)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| kr | <code>float</code> | <code>0.0025</code> | the rayleigh parameter |
| km | <code>float</code> | <code>0.0015</code> | the mie parameter |
| sunBrightness | <code>float</code> | <code>15</code> | The Sun brightness |
| exposure | <code>float</code> | <code>2.0</code> | the exposure, use for basic high dynamic range |
| wavelength | <code>Array.&lt;float&gt;</code> | <code>[0.650, 0.570, 0.475]</code> | the RGB color of the sun |
| lightDir | <code>Array.&lt;float&gt;</code> | <code>[1, 0, 0]</code> | The location of the light in (x,y,z) |

<a name="AbstractLayer.coordinateGrid_configuration"></a>

### AbstractLayer.coordinateGrid_configuration : [<code>configuration</code>](#AbstractLayer.configuration)
CoordinateGridLayer configuration

**Kind**: static typedef of [<code>AbstractLayer</code>](#AbstractLayer)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| longitudeSample | <code>float</code> | <code>15</code> | Longitude sampling in decimal degree |
| latitudeSample | <code>float</code> | <code>10</code> | Latitude sampling in decimal degree |
| coordinateSystem | [<code>configuration</code>](#AbstractProjection.configuration) \| [<code>azimuth_configuration</code>](#AbstractProjection.azimuth_configuration) \| [<code>mercator_configuration</code>](#AbstractProjection.mercator_configuration) |  | The coordinate system of the grid |
| longFormat | <code>String</code> | <code>&quot;Deg&quot;</code> | Representation of longitude axe(HMS, DMS, Deg) |
| latFormat | <code>String</code> | <code>&quot;Deg&quot;</code> | Representation of latitude axe(HMS, DMS, Deg) |
| tesselation | <code>Integer</code> | <code>2</code> | Tesselation order (only for latitude bands currently) |

<a name="AbstractLayer.geojson_configuration"></a>

### AbstractLayer.geojson_configuration : [<code>configuration</code>](#AbstractLayer.configuration)
GeoJson layer configuration

**Kind**: static typedef of [<code>AbstractLayer</code>](#AbstractLayer)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| url | <code>string</code> |  | the url of json data to load when attaching to globe |
| minLevel | <code>int</code> | <code>0</code> | minimum rendering level depending on tile level |
| maxLevel | <code>int</code> | <code>15</code> | maximum rendering level depending on tile level |
| callback | <code>function</code> |  | the callback function called when data are loaded. Data loaded are passed in parameter of the function. |

<a name="AbstractLayer.groundOverlay_configuration"></a>

### AbstractLayer.groundOverlay_configuration : [<code>configuration</code>](#AbstractLayer.configuration)
GroundOverlay Layer configuration

**Kind**: static typedef of [<code>AbstractLayer</code>](#AbstractLayer)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| quad | <code>Array.&lt;float&gt;</code> |  | An array of 4 points to define the area on the terrain to drape the image |
| image | <code>Object</code> \| <code>String</code> |  | the image to drape on the terrain, can be an Image element or a string (url of the image) |
| [flipY] | <code>boolean</code> | <code>true</code> | flip or not the image |

<a name="AbstractLayer.hipsCat_configuration"></a>

### AbstractLayer.hipsCat_configuration : [<code>configuration</code>](#AbstractLayer.configuration)
Hips catalogue configuration

**Kind**: static typedef of [<code>AbstractLayer</code>](#AbstractLayer)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| serviceUrl | <code>string</code> |  | Endpoint to reach the Hips catalogue |
| minOrder | <code>int</code> | <code>2</code> | min order |
| maxRequests | <code>int</code> | <code>4</code> | Max requests in parallel |
| invertY | <code>boolean</code> | <code>false</code> |  |

<a name="AbstractLayer.moc_configuration"></a>

### AbstractLayer.moc_configuration : [<code>configuration</code>](#AbstractLayer.configuration)
MocLayer configuration

**Kind**: static typedef of [<code>AbstractLayer</code>](#AbstractLayer)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| serviceUrl | <code>string</code> |  | service URL |
| startOrder | <code>int</code> | <code>2</code> | Starting order of HEALPix tiling |
| style | <code>Object</code> |  | See [FeatureStyle](#FeatureStyle) description |

<a name="AbstractLayer.tileWireFrame_configuration"></a>

### AbstractLayer.tileWireFrame_configuration : [<code>configuration</code>](#AbstractLayer.configuration)
TileWireFrameLayer configuration

**Kind**: static typedef of [<code>AbstractLayer</code>](#AbstractLayer)  
**Properties**

| Name | Default |
| --- | --- |
| outline | <code>false</code> | 

<a name="AbstractLayer.vector_configuration"></a>

### AbstractLayer.vector_configuration : [<code>configuration</code>](#AbstractLayer.configuration)
Vector layer configuration

**Kind**: static typedef of [<code>AbstractLayer</code>](#AbstractLayer)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| url | <code>string</code> |  | the url of json data to load when attaching to globe |
| minLevel | <code>int</code> | <code>0</code> | minimum rendering level depending on tile level |
| maxLevel | <code>int</code> | <code>15</code> | maximum rendering level depending on tile level |
| callback | <code>function</code> |  | the callback function called when data are loaded. Data loaded are passed in parameter of the function. |

<a name="AbstractRasterLayer"></a>

## AbstractRasterLayer ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
Base class for raster layer

**Kind**: global class  
**Extends**: [<code>AbstractLayer</code>](#AbstractLayer)  

* [AbstractRasterLayer](#AbstractRasterLayer) ⇐ [<code>AbstractLayer</code>](#AbstractLayer)
    * [new AbstractRasterLayer(type, options)](#new_AbstractRasterLayer_new)
    * _instance_
        * [.getGlobe()](#AbstractLayer+getGlobe)
        * [.getID()](#AbstractLayer+getID)
        * [.getName()](#AbstractLayer+getName)
        * [.getAttribution()](#AbstractLayer+getAttribution)
        * [.getCopyrightUrl()](#AbstractLayer+getCopyrightUrl)
        * [.getAck()](#AbstractLayer+getAck)
        * [.getIcon()](#AbstractLayer+getIcon)
        * [.getDescription()](#AbstractLayer+getDescription)
        * [.isVisible()](#AbstractLayer+isVisible)
        * [.setVisible()](#AbstractLayer+setVisible)
        * [.getOpacity()](#AbstractLayer+getOpacity)
        * [.setOpacity()](#AbstractLayer+setOpacity)
        * [.getProperties()](#AbstractLayer+getProperties)
        * [.getType()](#AbstractLayer+getType)
        * [.isPickable()](#AbstractLayer+isPickable)
        * [.isType()](#AbstractLayer+isType)
        * [.getServices()](#AbstractLayer+getServices)
        * [.getCoordinateSystem()](#AbstractLayer+getCoordinateSystem)
        * [._detach()](#AbstractLayer+_detach)
        * [.getBaseURl()](#AbstractLayer+getBaseURl)
        * [.getDataType()](#AbstractLayer+getDataType)
        * [.getFormat()](#AbstractLayer+getFormat)
        * [.isDeletable()](#AbstractLayer+isDeletable)
        * [.getColor()](#AbstractLayer+getColor)
        * [.getStyle()](#AbstractLayer+getStyle)
        * [.getAvailableServices()](#AbstractLayer+getAvailableServices)
    * _static_
        * [.configuration](#AbstractRasterLayer.configuration) : [<code>configuration</code>](#AbstractLayer.configuration)
        * [.bing_configuration](#AbstractRasterLayer.bing_configuration) : [<code>configuration</code>](#AbstractRasterLayer.configuration)
        * [.osm_configuration](#AbstractRasterLayer.osm_configuration) : [<code>configuration</code>](#AbstractRasterLayer.configuration)
        * [.wcsElevation_configuration](#AbstractRasterLayer.wcsElevation_configuration) : [<code>configuration</code>](#AbstractRasterLayer.configuration)
        * [.wmsElevation_configuration](#AbstractRasterLayer.wmsElevation_configuration) : [<code>wms_configuration</code>](#AbstractRasterLayer.wms_configuration)
        * [.wms_configuration](#AbstractRasterLayer.wms_configuration) : [<code>configuration</code>](#AbstractRasterLayer.configuration)
        * [.wmts_configuration](#AbstractRasterLayer.wmts_configuration) : [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)

<a name="new_AbstractRasterLayer_new"></a>

### new AbstractRasterLayer(type, options)

| Param | Type | Description |
| --- | --- | --- |
| type | [<code>LAYER</code>](#LAYER) | the type of the layer |
| options | [<code>configuration</code>](#AbstractRasterLayer.configuration) | Configuration properties for the AbstractRasterLayer. |

<a name="AbstractLayer+getGlobe"></a>

### abstractRasterLayer.getGlobe()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getGlobe</code>](#Layer+getGlobe)  
<a name="AbstractLayer+getID"></a>

### abstractRasterLayer.getID()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getID</code>](#Layer+getID)  
<a name="AbstractLayer+getName"></a>

### abstractRasterLayer.getName()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getName</code>](#Layer+getName)  
<a name="AbstractLayer+getAttribution"></a>

### abstractRasterLayer.getAttribution()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getAttribution</code>](#Layer+getAttribution)  
<a name="AbstractLayer+getCopyrightUrl"></a>

### abstractRasterLayer.getCopyrightUrl()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getCopyrightUrl</code>](#Layer+getCopyrightUrl)  
<a name="AbstractLayer+getAck"></a>

### abstractRasterLayer.getAck()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getAck</code>](#Layer+getAck)  
<a name="AbstractLayer+getIcon"></a>

### abstractRasterLayer.getIcon()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getIcon</code>](#Layer+getIcon)  
<a name="AbstractLayer+getDescription"></a>

### abstractRasterLayer.getDescription()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getDescription</code>](#Layer+getDescription)  
<a name="AbstractLayer+isVisible"></a>

### abstractRasterLayer.isVisible()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>isVisible</code>](#Layer+isVisible)  
<a name="AbstractLayer+setVisible"></a>

### abstractRasterLayer.setVisible()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>setVisible</code>](#Layer+setVisible)  
<a name="AbstractLayer+getOpacity"></a>

### abstractRasterLayer.getOpacity()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getOpacity</code>](#Layer+getOpacity)  
<a name="AbstractLayer+setOpacity"></a>

### abstractRasterLayer.setOpacity()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>setOpacity</code>](#Layer+setOpacity)  
<a name="AbstractLayer+getProperties"></a>

### abstractRasterLayer.getProperties()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getProperties</code>](#Layer+getProperties)  
<a name="AbstractLayer+getType"></a>

### abstractRasterLayer.getType()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getType</code>](#Layer+getType)  
<a name="AbstractLayer+isPickable"></a>

### abstractRasterLayer.isPickable()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>isPickable</code>](#Layer+isPickable)  
<a name="AbstractLayer+isType"></a>

### abstractRasterLayer.isType()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>isType</code>](#Layer+isType)  
<a name="AbstractLayer+getServices"></a>

### abstractRasterLayer.getServices()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getServices</code>](#Layer+getServices)  
<a name="AbstractLayer+getCoordinateSystem"></a>

### abstractRasterLayer.getCoordinateSystem()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getCoordinateSystem</code>](#Layer+getCoordinateSystem)  
<a name="AbstractLayer+_detach"></a>

### abstractRasterLayer._detach()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>_detach</code>](#Layer+_detach)  
<a name="AbstractLayer+getBaseURl"></a>

### abstractRasterLayer.getBaseURl()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getBaseURl</code>](#Layer+getBaseURl)  
<a name="AbstractLayer+getDataType"></a>

### abstractRasterLayer.getDataType()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getDataType</code>](#Layer+getDataType)  
<a name="AbstractLayer+getFormat"></a>

### abstractRasterLayer.getFormat()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getFormat</code>](#Layer+getFormat)  
<a name="AbstractLayer+isDeletable"></a>

### abstractRasterLayer.isDeletable()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>isDeletable</code>](#Layer+isDeletable)  
<a name="AbstractLayer+getColor"></a>

### abstractRasterLayer.getColor()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getColor</code>](#Layer+getColor)  
<a name="AbstractLayer+getStyle"></a>

### abstractRasterLayer.getStyle()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getStyle</code>](#Layer+getStyle)  
<a name="AbstractLayer+getAvailableServices"></a>

### abstractRasterLayer.getAvailableServices()
**Kind**: instance method of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Implements**: [<code>getAvailableServices</code>](#Layer+getAvailableServices)  
<a name="AbstractRasterLayer.configuration"></a>

### AbstractRasterLayer.configuration : [<code>configuration</code>](#AbstractLayer.configuration)
AbstractRasterLayer configuration

**Kind**: static typedef of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| tilePixelSize | <code>int</code> |  | the image size of a tile in pixels |
| tiling |  |  | Tiling |
| numberOfLevels | <code>int</code> |  | number of levels in the pyramidal tiles |
| geoBound |  | <code></code> | geography boundary |
| coordinates |  | <code></code> |  |
| zIndex | <code>int</code> | <code>0</code> |  |
| crossOrigin | <code>string</code> | <code>&quot;\&quot;anonymous\&quot;&quot;</code> |  |
| baseUrl | <code>string</code> |  |  |
| cache |  |  |  |

<a name="AbstractRasterLayer.bing_configuration"></a>

### AbstractRasterLayer.bing_configuration : [<code>configuration</code>](#AbstractRasterLayer.configuration)
Bing layer configuration

**Kind**: static typedef of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| baseLevel | <code>int</code> | <code>2</code> |  |
| onready | [<code>onreadyCallback</code>](#onreadyCallback) |  | CallBack function. |
| imageSet | <code>String</code> |  | the image set to use, can be Aerial, Road |
| key | <code>String</code> |  | the bing key to use |

<a name="AbstractRasterLayer.osm_configuration"></a>

### AbstractRasterLayer.osm_configuration : [<code>configuration</code>](#AbstractRasterLayer.configuration)
Open Street Map configuration

**Kind**: static typedef of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| tilePixelSize | <code>int</code> | <code>256</code> | 
| baseLevel | <code>int</code> | <code>2</code> | 
| numberOfLevels | <code>int</code> | <code>21</code> | 

<a name="AbstractRasterLayer.wcsElevation_configuration"></a>

### AbstractRasterLayer.wcsElevation_configuration : [<code>configuration</code>](#AbstractRasterLayer.configuration)
WCSElevation configuration

**Kind**: static typedef of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| tilePixelSize | <code>int</code> | <code>33</code> |  |
| numberOfLevels | <code>int</code> | <code>21</code> |  |
| baseUrl | <code>string</code> |  | the base Url to access the WCS server |
| coverage | <code>string</code> |  | the name of the coverage to use (WCS parameter) |
| crs | <code>string</code> |  | the coordinate reference system to use (WCS parameter) |
| outputCRS | <code>string</code> | <code>&quot;crs&quot;</code> | for 2.0 |
| version | <code>string</code> |  | 2.0.x or 1.0.x is supported |
| scale | <code>float</code> | <code>1</code> | elevation scale value |
| format | <code>string</code> | <code>&quot;&#x27;image/x-aaigrid&#x27;&quot;</code> |  |
| minElevation | <code>float</code> | <code>0</code> |  |

<a name="AbstractRasterLayer.wmsElevation_configuration"></a>

### AbstractRasterLayer.wmsElevation_configuration : [<code>wms_configuration</code>](#AbstractRasterLayer.wms_configuration)
WCSElevation configuration

**Kind**: static typedef of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| tilePixelSize | <code>int</code> | <code>33</code> | 

<a name="AbstractRasterLayer.wms_configuration"></a>

### AbstractRasterLayer.wms_configuration : [<code>configuration</code>](#AbstractRasterLayer.configuration)
Configuration parameters to query a Web Map Service (WMS)

**Kind**: static typedef of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| tilePixelSize | <code>int</code> | <code>256</code> | tile in pixels |
| numberOfLevels | <code>int</code> | <code>21</code> | number of levels |
| version | <code>string</code> | <code>&quot;\&quot;1.1.1\&quot;&quot;</code> | WMS version |
| transparent | <code>string</code> |  |  |
| time | <code>string</code> |  | Time dimension |
| format | <code>string</code> | <code>&quot;\&quot;image/jpeg\&quot;&quot;</code> | output image format |
| layers | <code>string</code> |  | names of the layer |
| styles | <code>string</code> |  | Styled Layers Descriptor for each layer |

<a name="AbstractRasterLayer.wmts_configuration"></a>

### AbstractRasterLayer.wmts_configuration : [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)
Configuration parameters to query a Web Map Tile Service (WMTS)

**Kind**: static typedef of [<code>AbstractRasterLayer</code>](#AbstractRasterLayer)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| version | <code>string</code> | <code>&quot;\&quot;1.0.0\&quot;&quot;</code> | WMTS version |
| layer | <code>string</code> |  | basic unit of geographic information that may be requested as a map from a server |
| matrixSet | <code>string</code> |  | The name of pyramidal images |
| startLevel | <code>int</code> |  | Start level of the index |
| style | <code>string</code> |  | Styled Layers Descriptor |

<a name="HipsMetadata"></a>

## HipsMetadata
Hips data model

**Kind**: global class  

* [HipsMetadata](#HipsMetadata)
    * [new HipsMetadata(baseUrl)](#new_HipsMetadata_new)
    * [.GeneralWavelength](#HipsMetadata+GeneralWavelength)
    * [.HipsFrame](#HipsMetadata+HipsFrame)
    * [.HipsTileFormat](#HipsMetadata+HipsTileFormat)
    * [.Sampling](#HipsMetadata+Sampling)
    * [.PixelOverlay](#HipsMetadata+PixelOverlay)
    * [.SkyVal](#HipsMetadata+SkyVal)
    * [.DataProductType](#HipsMetadata+DataProductType)
    * [.SubTypeData](#HipsMetadata+SubTypeData)
    * [.getHipsMetadata()](#HipsMetadata+getHipsMetadata) ⇒ [<code>HIPS_METADATA</code>](#HIPS_METADATA)
    * [.getBaseUrl()](#HipsMetadata+getBaseUrl) ⇒ <code>string</code>

<a name="new_HipsMetadata_new"></a>

### new HipsMetadata(baseUrl)

| Param |
| --- |
| baseUrl | 

<a name="HipsMetadata+GeneralWavelength"></a>

### hipsMetadata.GeneralWavelength
Supported [wavelength](#GENERAL_WAVELENGTH)

**Kind**: instance property of [<code>HipsMetadata</code>](#HipsMetadata)  
<a name="HipsMetadata+HipsFrame"></a>

### hipsMetadata.HipsFrame
Supported [Hips frame](#HIPS_FRAME)

**Kind**: instance property of [<code>HipsMetadata</code>](#HipsMetadata)  
<a name="HipsMetadata+HipsTileFormat"></a>

### hipsMetadata.HipsTileFormat
Supported [Hips tile format](#HIPS_TILE_FORMAT)

**Kind**: instance property of [<code>HipsMetadata</code>](#HipsMetadata)  
<a name="HipsMetadata+Sampling"></a>

### hipsMetadata.Sampling
Supported [Sampling](#SAMPLING)

**Kind**: instance property of [<code>HipsMetadata</code>](#HipsMetadata)  
<a name="HipsMetadata+PixelOverlay"></a>

### hipsMetadata.PixelOverlay
Supported [pixel overlay](#PIXEL_OVERLAY)

**Kind**: instance property of [<code>HipsMetadata</code>](#HipsMetadata)  
<a name="HipsMetadata+SkyVal"></a>

### hipsMetadata.SkyVal
Supported [SkyVal](#SKY_VAL)

**Kind**: instance property of [<code>HipsMetadata</code>](#HipsMetadata)  
<a name="HipsMetadata+DataProductType"></a>

### hipsMetadata.DataProductType
Supported [DataProductType](#DATA_PRODUCT_TYPE)

**Kind**: instance property of [<code>HipsMetadata</code>](#HipsMetadata)  
<a name="HipsMetadata+SubTypeData"></a>

### hipsMetadata.SubTypeData
Supported [SubTypeData](#SUB_TYPE_DATA)

**Kind**: instance property of [<code>HipsMetadata</code>](#HipsMetadata)  
<a name="HipsMetadata+getHipsMetadata"></a>

### hipsMetadata.getHipsMetadata() ⇒ [<code>HIPS_METADATA</code>](#HIPS_METADATA)
Returns the Hips metadata.

**Kind**: instance method of [<code>HipsMetadata</code>](#HipsMetadata)  
<a name="HipsMetadata+getBaseUrl"></a>

### hipsMetadata.getBaseUrl() ⇒ <code>string</code>
Returns base URL

**Kind**: instance method of [<code>HipsMetadata</code>](#HipsMetadata)  
**Returns**: <code>string</code> - the URL of the Hips  
<a name="OSData"></a>

## OSData
OpenSearch renderable

**Kind**: global class  

* [OSData](#OSData)
    * [new OSData(layer, tile, p)](#new_OSData_new)
    * [.traverse(tile)](#OSData+traverse)
    * [.dispose(renderContext, tilePool)](#OSData+dispose)

<a name="new_OSData_new"></a>

### new OSData(layer, tile, p)

| Param | Type | Description |
| --- | --- | --- |
| layer | [<code>AbstractLayer</code>](#AbstractLayer) | layer |
| tile | [<code>Tile</code>](#Tile) | Tile |
| p |  | Parent object |

<a name="OSData+traverse"></a>

### osData.traverse(tile)
Traverse

**Kind**: instance method of [<code>OSData</code>](#OSData)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="OSData+dispose"></a>

### osData.dispose(renderContext, tilePool)
Dispose renderable data from tile

**Kind**: instance method of [<code>OSData</code>](#OSData)  

| Param |
| --- |
| renderContext | 
| tilePool | 

<a name="AbstractNavigation"></a>

## AbstractNavigation ⇐ [<code>Event</code>](#Event)
The active navigation object can normally be obtained from the [Mizar#getNavigation](Mizar#getNavigation) method of the Mizar instance.
Client implementations should not normally instantiate this class directly.

**Kind**: global class  
**Extends**: [<code>Event</code>](#Event)  
**Implements**: [<code>Navigation</code>](#Navigation)  
**See**

- [NavigationHandlerFactory](#module_Navigation.NavigationHandlerFactory) the possible handlers
- [MouseNavigationHandler](#module_Navigation.MouseNavigationHandler) for its options when it is set by default
- [KeyboardNavigationHandler](#module_Navigation.KeyboardNavigationHandler) for its options when it is set by default
- [TouchNavigationHandler](#module_Navigation.TouchNavigationHandler) for its options when isMobile is set to True


* [AbstractNavigation](#AbstractNavigation) ⇐ [<code>Event</code>](#Event)
    * [new AbstractNavigation(type, ctx, [options])](#new_AbstractNavigation_new)
    * _instance_
        * [.getType()](#AbstractNavigation+getType) ⇒ <code>string</code>
        * [.getOptions()](#AbstractNavigation+getOptions) ⇒ <code>Object</code>
        * [.start()](#AbstractNavigation+start)
        * [.stop()](#AbstractNavigation+stop)
        * [.stopAnimations()](#AbstractNavigation+stopAnimations)
        * [.getFov()](#AbstractNavigation+getFov) ⇒ <code>Array.&lt;float&gt;</code>
        * [.getCenter()](#AbstractNavigation+getCenter) ⇒ <code>Array.&lt;float&gt;</code>
        * *[.rotate(dx, dy)](#AbstractNavigation+rotate)*
        * *[.pan(dx, dy)](#AbstractNavigation+pan)*
        * *[.zoom(delta, scale)](#AbstractNavigation+zoom)*
        * *[.zoomTo(geoPos, options)](#AbstractNavigation+zoomTo)*
        * *[.computeViewMatrix()](#AbstractNavigation+computeViewMatrix)*
        * [.toViewMatrix(mat, fov, duration, callback)](#AbstractNavigation+toViewMatrix)
        * [.getRenderContext()](#AbstractNavigation+getRenderContext) ⇒ [<code>RenderContext</code>](#RenderContext)
        * [.setRenderContext(renderContext)](#AbstractNavigation+setRenderContext)
    * _static_
        * [.configuration](#AbstractNavigation.configuration) : <code>Object</code>
        * [.astro_configuration](#AbstractNavigation.astro_configuration) : [<code>configuration</code>](#AbstractNavigation.configuration)
        * [.flat_configuration](#AbstractNavigation.flat_configuration) : [<code>configuration</code>](#AbstractNavigation.configuration)
        * [.googleMouse_configuration](#AbstractNavigation.googleMouse_configuration) : <code>Object</code>
        * [.keyboard_configuration](#AbstractNavigation.keyboard_configuration) : <code>Object</code>
        * [.mouse_configuration](#AbstractNavigation.mouse_configuration) : <code>Object</code>
        * [.planet_configuration](#AbstractNavigation.planet_configuration) : [<code>configuration</code>](#AbstractNavigation.configuration)
        * [.touch_configuration](#AbstractNavigation.touch_configuration) : <code>Object</code>

<a name="new_AbstractNavigation_new"></a>

### new AbstractNavigation(type, ctx, [options])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| type | [<code>NAVIGATION</code>](#NAVIGATION) |  | type of navigation |
| ctx | [<code>AbstractContext</code>](#AbstractContext) |  | context |
| [options] | [<code>configuration</code>](#AbstractNavigation.configuration) | <code>{}</code> | options for navigation |

<a name="AbstractNavigation+getType"></a>

### abstractNavigation.getType() ⇒ <code>string</code>
Returns the [type](TYPE) of navigation.
The type can take one of the following value : AstroNavigation, FlatNavigation, PlanetNavigation

**Kind**: instance method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>getType</code>](#Navigation+getType)  
**Returns**: <code>string</code> - the name of the navigation class, which is used  
<a name="AbstractNavigation+getOptions"></a>

### abstractNavigation.getOptions() ⇒ <code>Object</code>
Returns the navigation's options given at the initialisation.

**Kind**: instance method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>getOptions</code>](#Navigation+getOptions)  
**Returns**: <code>Object</code> - Options  
<a name="AbstractNavigation+start"></a>

### abstractNavigation.start()
Starts the navigation.

**Kind**: instance method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>start</code>](#Navigation+start)  
<a name="AbstractNavigation+stop"></a>

### abstractNavigation.stop()
Stops the navigation.

**Kind**: instance method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>stop</code>](#Navigation+stop)  
<a name="AbstractNavigation+stopAnimations"></a>

### abstractNavigation.stopAnimations()
Stops the animations.

**Kind**: instance method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>stopAnimations</code>](#Navigation+stopAnimations)  
<a name="AbstractNavigation+getFov"></a>

### abstractNavigation.getFov() ⇒ <code>Array.&lt;float&gt;</code>
Returns the field of view in decimal degree.

**Kind**: instance method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>getFov</code>](#Navigation+getFov)  
**Returns**: <code>Array.&lt;float&gt;</code> - the Field of view [fov along width, fov along height]  
<a name="AbstractNavigation+getCenter"></a>

### abstractNavigation.getCenter() ⇒ <code>Array.&lt;float&gt;</code>
Returns the center of the field of view.

**Kind**: instance method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>getCenter</code>](#Navigation+getCenter)  
**Returns**: <code>Array.&lt;float&gt;</code> - the center in decimal degree of the field of view [longitude, latitude]  
<a name="AbstractNavigation+rotate"></a>

### *abstractNavigation.rotate(dx, dy)*
Rotates the camera.

**Kind**: instance abstract method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>rotate</code>](#Navigation+rotate)  

| Param | Type | Description |
| --- | --- | --- |
| dx | <code>float</code> | Window delta x |
| dy | <code>float</code> | Window delta y |

<a name="AbstractNavigation+pan"></a>

### *abstractNavigation.pan(dx, dy)*
Pans the camera to a direction up/down or left/right with the same distance from the object

**Kind**: instance abstract method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>pan</code>](#Navigation+pan)  

| Param | Type | Description |
| --- | --- | --- |
| dx | <code>float</code> | Window direction left/right |
| dy | <code>float</code> | Window direction up/down |

<a name="AbstractNavigation+zoom"></a>

### *abstractNavigation.zoom(delta, scale)*
Applies zooming.

**Kind**: instance abstract method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>zoom</code>](#Navigation+zoom)  

| Param | Type | Description |
| --- | --- | --- |
| delta | <code>float</code> | Delta zoom |
| scale | <code>float</code> | Scale |

<a name="AbstractNavigation+zoomTo"></a>

### *abstractNavigation.zoomTo(geoPos, options)*
Zooms to a 2D position (longitude, latitude).

**Kind**: instance abstract method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>zoomTo</code>](#Navigation+zoomTo)  

| Param | Type | Description |
| --- | --- | --- |
| geoPos | <code>Array.&lt;float&gt;</code> | spatial position in decimal degree [longitude, latitude] |
| options | <code>Object</code> | options for zoomTo |

<a name="AbstractNavigation+computeViewMatrix"></a>

### *abstractNavigation.computeViewMatrix()*
Computes the view matrix

**Kind**: instance abstract method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>computeViewMatrix</code>](#Navigation+computeViewMatrix)  
<a name="AbstractNavigation+toViewMatrix"></a>

### abstractNavigation.toViewMatrix(mat, fov, duration, callback)
Basic animation from current view matrix to the given one

**Kind**: instance method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>toViewMatrix</code>](#Navigation+toViewMatrix)  

| Param | Type | Description |
| --- | --- | --- |
| mat | <code>Array.&lt;Object&gt;</code> | Destination view matrix (array of 16) |
| fov | <code>int</code> | Final zooming fov in degrees |
| duration | <code>int</code> | Duration of animation in milliseconds |
| callback | [<code>navigationCallback</code>](#navigationCallback) | Callback at the end of animation |

<a name="AbstractNavigation+getRenderContext"></a>

### abstractNavigation.getRenderContext() ⇒ [<code>RenderContext</code>](#RenderContext)
Returns the rendering context.

**Kind**: instance method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>getRenderContext</code>](#Navigation+getRenderContext)  
**Returns**: [<code>RenderContext</code>](#RenderContext) - the rendering context  
<a name="AbstractNavigation+setRenderContext"></a>

### abstractNavigation.setRenderContext(renderContext)
Sets the rendering context

**Kind**: instance method of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Implements**: [<code>setRenderContext</code>](#Navigation+setRenderContext)  

| Param | Type | Description |
| --- | --- | --- |
| renderContext | [<code>RenderContext</code>](#RenderContext) | the rendering context to set |

<a name="AbstractNavigation.configuration"></a>

### AbstractNavigation.configuration : <code>Object</code>
Navigation configuration

**Kind**: static typedef of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| inertia | <code>boolean</code> | <code>false</code> | Animation simulating inertia for camera's navigation |
| inertiaAnimation | [<code>inertia_configuration</code>](#AbstractAnimation.inertia_configuration) |  | Inertia Animation is used when <i>inertia</i> is true |
| handlers | <code>Array.&lt;Object&gt;</code> |  | = [[MouseNavigationHandler](#module_Navigation.MouseNavigationHandler),[KeyboardNavigationHandler](#module_Navigation.KeyboardNavigationHandler)[,[TouchNavigationHandler](#module_Navigation.TouchNavigationHandler)]] |
| mouse | [<code>mouse_configuration</code>](#AbstractNavigation.mouse_configuration) |  | Mouse navigation configuration when <i>handlers</i> is not defined |
| keyboard | [<code>keyboard_configuration</code>](#AbstractNavigation.keyboard_configuration) |  | Keyboard navigation configuration when <i>handlers</i> is not defined |
| isMobile | <code>boolean</code> | <code>false</code> | [TouchNavigationHandler](#module_Navigation.TouchNavigationHandler) configuration when <i>handlers</i> is not defined, sets to true this parameter to support mobile device |

<a name="AbstractNavigation.astro_configuration"></a>

### AbstractNavigation.astro_configuration : [<code>configuration</code>](#AbstractNavigation.configuration)
Astro navigation configuration

**Kind**: static typedef of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| initTarget | <code>Array.&lt;float&gt;</code> | <code>[0,0]</code> | initial target of the camera in decimal degree (longitude, latitude) |
| initFov | <code>float</code> | <code>0.001</code> | initial field of view of the camera in decimal degree |
| minFov | <code>float</code> | <code>0.001</code> | Minimal field of view of the camera in decimal degree |
| maxFov | <code>float</code> | <code>100</code> | Maximal field of view of the camera in decimal degree |
| up | <code>Array.&lt;float&gt;</code> | <code>[0.0, 0.0, 1.0]</code> | Up vector that defines the north |

<a name="AbstractNavigation.flat_configuration"></a>

### AbstractNavigation.flat_configuration : [<code>configuration</code>](#AbstractNavigation.configuration)
Flat navigation configuration

**Kind**: static typedef of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| initTarget | <code>Array.&lt;float&gt;</code> | <code>[0, 0, 5.0 * RADIUS_PLANET]</code> | Target in decimal degree (longitude, latitude, distance in meter) at initialisation. distance in meter is optional. |
| minDistance | <code>float</code> | <code>60000</code> | The minimum distance in meters from the surface of the globe or options.initTarget[2] when this one is inferior to options.minDistance |
| maxDistance | <code>float</code> | <code>5.0 * RADIUS_PLANET</code> | The maximum distance in meters or options.initTarget[2] when this one is superior to options.maxDistance |

<a name="AbstractNavigation.googleMouse_configuration"></a>

### AbstractNavigation.googleMouse_configuration : <code>Object</code>
Google mouse navigation handler configuration

**Kind**: static typedef of [<code>AbstractNavigation</code>](#AbstractNavigation)  
<a name="AbstractNavigation.keyboard_configuration"></a>

### AbstractNavigation.keyboard_configuration : <code>Object</code>
Keyboard navigation handler configuration

**Kind**: static typedef of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| panFactor | <code>float</code> | <code>10.0</code> | Factor for panning within the scene |
| zoomFactor | <code>float</code> | <code>1.0</code> | Factor for zooming into the scene |
| installOnDocument | <code>boolean</code> | <code>false</code> | True to install the event listener on the document and not on the canvas |

<a name="AbstractNavigation.mouse_configuration"></a>

### AbstractNavigation.mouse_configuration : <code>Object</code>
Mouse navigation handler configuration

**Kind**: static typedef of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| panButton | <code>float</code> | <code>0</code> |  |
| rotateButton | <code>float</code> | <code>1</code> |  |
| zoomOnDblClick | <code>boolean</code> | <code>false</code> | if true defines animation on double click |
| zoomOptions | <code>Object</code> |  | @see look at options in [zoomTo](#Navigation+zoomTo) |

<a name="AbstractNavigation.planet_configuration"></a>

### AbstractNavigation.planet_configuration : [<code>configuration</code>](#AbstractNavigation.configuration)
Flat navigation configuration

**Kind**: static typedef of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| initTarget | <code>Array.&lt;float&gt;</code> | <code>[0, 0, 3.0 * RADIUS_PLANET]</code> | Target in decimal degree (longitude, latitude, distance in meter) at initialisation. distance in meter is optional. |
| minDistance | <code>int</code> | <code>0</code> | the minimum distance sets to 60 Km by default or options.initTarget[2] when this one is inferior to options.minDistance |
| maxDistance | <code>int</code> | <code>3*RADIUS_PLANET</code> | the maximum distance sets to 3*RADIUS_PLANET by default or options.initTarget[2] when this one is superior to options.maxDistance |
| updateViewMatrix | <code>boolean</code> | <code>false</code> | indicating if view matrix must be updated on initialization. |

<a name="AbstractNavigation.touch_configuration"></a>

### AbstractNavigation.touch_configuration : <code>Object</code>
Touch navigation handler configuration

**Kind**: static typedef of [<code>AbstractNavigation</code>](#AbstractNavigation)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| inversed | <code>boolean</code> | <code>false</code> | if true inverse the sens of touching events |
| zoomOnDblClick | <code>boolean</code> | <code>false</code> | if true defines animation on double click |

<a name="KMLParser constructor"></a>

## KMLParser constructor
**Kind**: global class  
<a name="ParserFactory"></a>

## ParserFactory
Parser Factory

**Kind**: global class  
<a name="ParserFactory+getKML"></a>

### parserFactory.getKML() ⇒ <code>KMLParser</code>
Get the KML Parser

**Kind**: instance method of [<code>ParserFactory</code>](#ParserFactory)  
**Returns**: <code>KMLParser</code> - KML parser  
<a name="AbstractProjection"></a>

## AbstractProjection
Abstract class for projections.
A map projection is one of many methods used to represent the 3-dimensional surface of the earth or other round body
on a 2-dimensional plane in cartography. The creation of a map projection involves two steps :
<ul>
    <li>selection of a model for the shape of the body (choosing between a sphere or ellipsoid),</li>
    <li>transform planetographic coordinates to plane coordinates.</li>
</ul>

**Kind**: global class  
**Implements**: [<code>Projection</code>](#Projection)  

* [AbstractProjection](#AbstractProjection)
    * [new AbstractProjection(projectionCenter, geoBound, options)](#new_AbstractProjection_new)
    * _instance_
        * [.getProjectionCenter()](#AbstractProjection+getProjectionCenter)
        * [.getGeoBound()](#AbstractProjection+getGeoBound)
        * *[.unProject()](#AbstractProjection+unProject)*
        * *[.project()](#AbstractProjection+project)*
    * _static_
        * [.configuration](#AbstractProjection.configuration) : <code>Object</code>
        * [.azimuth_configuration](#AbstractProjection.azimuth_configuration) : [<code>configuration</code>](#AbstractProjection.configuration)
        * [.mercator_configuration](#AbstractProjection.mercator_configuration) : [<code>configuration</code>](#AbstractProjection.configuration)

<a name="new_AbstractProjection_new"></a>

### new AbstractProjection(projectionCenter, geoBound, options)

| Param | Type | Description |
| --- | --- | --- |
| projectionCenter | <code>Array.&lt;float&gt;</code> | the projection center as (longitude, latitude) |
| geoBound | <code>Array.&lt;float&gt;</code> | Geo boundary as [minLongitude, minLatitude, maxLongitude, maxLatitude] |
| options | [<code>configuration</code>](#AbstractProjection.configuration) | Not used currently |

<a name="AbstractProjection+getProjectionCenter"></a>

### abstractProjection.getProjectionCenter()
**Kind**: instance method of [<code>AbstractProjection</code>](#AbstractProjection)  
**Implements**: [<code>getProjectionCenter</code>](#Projection+getProjectionCenter)  
<a name="AbstractProjection+getGeoBound"></a>

### abstractProjection.getGeoBound()
**Kind**: instance method of [<code>AbstractProjection</code>](#AbstractProjection)  
**Implements**: [<code>getGeoBound</code>](#Projection+getGeoBound)  
<a name="AbstractProjection+unProject"></a>

### *abstractProjection.unProject()*
**Kind**: instance abstract method of [<code>AbstractProjection</code>](#AbstractProjection)  
**Implements**: [<code>unProject</code>](#Projection+unProject)  
<a name="AbstractProjection+project"></a>

### *abstractProjection.project()*
**Kind**: instance abstract method of [<code>AbstractProjection</code>](#AbstractProjection)  
**Implements**: [<code>project</code>](#Projection+project)  
<a name="AbstractProjection.configuration"></a>

### AbstractProjection.configuration : <code>Object</code>
Base projection configuration

**Kind**: static typedef of [<code>AbstractProjection</code>](#AbstractProjection)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| projectionName | [<code>PROJECTION</code>](#PROJECTION) | Name of the projection |

<a name="AbstractProjection.azimuth_configuration"></a>

### AbstractProjection.azimuth_configuration : [<code>configuration</code>](#AbstractProjection.configuration)
Azimuthal projection configuration

**Kind**: static typedef of [<code>AbstractProjection</code>](#AbstractProjection)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| pole | <code>string</code> | <code>&quot;\&quot;north\&quot;&quot;</code> | Projection center. It can be "north" or "south" |

<a name="AbstractProjection.mercator_configuration"></a>

### AbstractProjection.mercator_configuration : [<code>configuration</code>](#AbstractProjection.configuration)
Mercator projection configuration

**Kind**: static typedef of [<code>AbstractProjection</code>](#AbstractProjection)  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| lambda0 | <code>float</code> | <code>0.0</code> | the longitude of an arbitrary central meridian usually(but not always) Greenwich, in degrees (default value is 0) |

<a name="BatchRenderable"></a>

## BatchRenderable
Base renderable

**Kind**: global class  

* [BatchRenderable](#BatchRenderable)
    * [.remove(geometry)](#BatchRenderable+remove)
    * [.add(geometry, tile)](#BatchRenderable+add)
    * [.dispose(renderContext)](#BatchRenderable+dispose)
    * [.bindBuffers(renderContext)](#BatchRenderable+bindBuffers)

<a name="BatchRenderable+remove"></a>

### batchRenderable.remove(geometry)
Remove a geometry from the renderable

**Kind**: instance method of [<code>BatchRenderable</code>](#BatchRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| geometry | <code>JSON</code> | Geometry |

<a name="BatchRenderable+add"></a>

### batchRenderable.add(geometry, tile)
Add a feature to the renderable

**Kind**: instance method of [<code>BatchRenderable</code>](#BatchRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| geometry | <code>JSON</code> | Geometry |
| tile | <code>?</code> | Tile |

<a name="BatchRenderable+dispose"></a>

### batchRenderable.dispose(renderContext)
Dispose graphics data

**Kind**: instance method of [<code>BatchRenderable</code>](#BatchRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| renderContext | <code>renderContext</code> | Render context |

<a name="BatchRenderable+bindBuffers"></a>

### batchRenderable.bindBuffers(renderContext)
Must be call before rendering

**Kind**: instance method of [<code>BatchRenderable</code>](#BatchRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| renderContext | <code>renderContext</code> | Render context |

<a name="BoundingBox"></a>

## BoundingBox
Bounding Box

**Kind**: global class  

* [BoundingBox](#BoundingBox)
    * [new BoundingBox(min, max)](#new_BoundingBox_new)
    * [.extend(x, y, z)](#BoundingBox+extend)
    * [.compute(vertices, length, stride)](#BoundingBox+compute)
    * [.getCorner(pos)](#BoundingBox+getCorner) ⇒ <code>?</code>
    * [.getCenter()](#BoundingBox+getCenter) ⇒ <code>?</code>
    * [.getRadius()](#BoundingBox+getRadius) ⇒ <code>float</code>

<a name="new_BoundingBox_new"></a>

### new BoundingBox(min, max)

| Param | Type | Description |
| --- | --- | --- |
| min | <code>Array.&lt;float&gt;</code> | Min corner as 3D point (array of 3 float) |
| max | <code>Array.&lt;float&gt;</code> | Max corner as 3D point (array of 3 float) |

<a name="BoundingBox+extend"></a>

### boundingBox.extend(x, y, z)
Extent the bounding box with the given point

**Kind**: instance method of [<code>BoundingBox</code>](#BoundingBox)  

| Param | Type | Description |
| --- | --- | --- |
| x | <code>float</code> | Coord x of extent point |
| y | <code>float</code> | Coord y of extent point |
| z | <code>float</code> | Coord z of extent point |

<a name="BoundingBox+compute"></a>

### boundingBox.compute(vertices, length, stride)
Compute the bounding box from an array of vertices

**Kind**: instance method of [<code>BoundingBox</code>](#BoundingBox)  

| Param | Type | Description |
| --- | --- | --- |
| vertices | <code>Array.&lt;float&gt;</code> | All coords as array of multiple of 3 float) |
| length | <code>float</code> | Vertices array length |
| stride | <code>float</code> | Stride (3 by default) |

<a name="BoundingBox+getCorner"></a>

### boundingBox.getCorner(pos) ⇒ <code>?</code>
Get the corner of a bounding box

**Kind**: instance method of [<code>BoundingBox</code>](#BoundingBox)  
**Returns**: <code>?</code> - Corner  

| Param | Type | Description |
| --- | --- | --- |
| pos | <code>float</code> | Position |

<a name="BoundingBox+getCenter"></a>

### boundingBox.getCenter() ⇒ <code>?</code>
Get the center of a bounding box

**Kind**: instance method of [<code>BoundingBox</code>](#BoundingBox)  
**Returns**: <code>?</code> - Center  
<a name="BoundingBox+getRadius"></a>

### boundingBox.getRadius() ⇒ <code>float</code>
Get the radius of a bounding box

**Kind**: instance method of [<code>BoundingBox</code>](#BoundingBox)  
**Returns**: <code>float</code> - Radius  
<a name="Bucket"></a>

## Bucket
Bucket constructor for ConvexPolygonRenderer

**Kind**: global class  

* [Bucket](#Bucket)
    * [new Bucket(layer, style)](#new_Bucket_new)
    * [new Bucket(layer, style)](#new_Bucket_new)
    * [new Bucket(layer)](#new_Bucket_new)
    * [.isCompatible(style)](#Bucket+isCompatible) ⇒ <code>boolean</code>
    * [.createRenderable()](#Bucket+createRenderable) ⇒ [<code>Renderable</code>](#Renderable)
    * [.createRenderable()](#Bucket+createRenderable) ⇒ [<code>Renderable</code>](#Renderable)
    * [.isCompatible(style)](#Bucket+isCompatible) ⇒ <code>Boolean</code>
    * [.createRenderable()](#Bucket+createRenderable) ⇒ [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)

<a name="new_Bucket_new"></a>

### new Bucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="new_Bucket_new"></a>

### new Bucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="new_Bucket_new"></a>

### new Bucket(layer)

| Param |
| --- |
| layer | 

<a name="Bucket+isCompatible"></a>

### bucket.isCompatible(style) ⇒ <code>boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: <code>boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="Bucket+createRenderable"></a>

### bucket.createRenderable() ⇒ [<code>Renderable</code>](#Renderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: [<code>Renderable</code>](#Renderable) - Renderable  
<a name="Bucket+createRenderable"></a>

### bucket.createRenderable() ⇒ [<code>Renderable</code>](#Renderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: [<code>Renderable</code>](#Renderable) - Renderable  
<a name="Bucket+isCompatible"></a>

### bucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="Bucket+createRenderable"></a>

### bucket.createRenderable() ⇒ [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable) - Renderable  
<a name="Renderable"></a>

## Renderable
Renderable constructor
            Attach to a bucket

**Kind**: global class  

* [Renderable](#Renderable)
    * [new Renderable(bucket)](#new_Renderable_new)
    * [new Renderable(bucket)](#new_Renderable_new)
    * [.add()](#Renderable+add) ⇒
    * [.remove(geometry)](#Renderable+remove)
    * [.dispose(renderContext)](#Renderable+dispose)
    * [.add(geometry)](#Renderable+add) ⇒ <code>Boolean</code>
    * [.remove(geometry)](#Renderable+remove)
    * [.dispose(renderContext)](#Renderable+dispose)

<a name="new_Renderable_new"></a>

### new Renderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="new_Renderable_new"></a>

### new Renderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="Renderable+add"></a>

### renderable.add() ⇒
Add the geometry to the renderable

**Kind**: instance method of [<code>Renderable</code>](#Renderable)  
**Returns**: if the geometry has been successfully added to the renderable  
<a name="Renderable+remove"></a>

### renderable.remove(geometry)
Remove the geometry from the renderable

**Kind**: instance method of [<code>Renderable</code>](#Renderable)  

| Param |
| --- |
| geometry | 

<a name="Renderable+dispose"></a>

### renderable.dispose(renderContext)
Dispose the renderable : remove all buffers

**Kind**: instance method of [<code>Renderable</code>](#Renderable)  

| Param |
| --- |
| renderContext | 

<a name="Renderable+add"></a>

### renderable.add(geometry) ⇒ <code>Boolean</code>
Add a geometry to the renderable

**Kind**: instance method of [<code>Renderable</code>](#Renderable)  
**Returns**: <code>Boolean</code> - If the geometry has been successfully added to the renderable  

| Param |
| --- |
| geometry | 

<a name="Renderable+remove"></a>

### renderable.remove(geometry)
Remove a geometry from the renderable

**Kind**: instance method of [<code>Renderable</code>](#Renderable)  

| Param |
| --- |
| geometry | 

<a name="Renderable+dispose"></a>

### renderable.dispose(renderContext)
Dispose the renderable

**Kind**: instance method of [<code>Renderable</code>](#Renderable)  

| Param |
| --- |
| renderContext | 

<a name="ConvexPolygonRenderer"></a>

## ConvexPolygonRenderer ⇐ [<code>VectorRenderer</code>](#VectorRenderer)
ConvexPolygonRenderer  constructor

**Kind**: global class  
**Extends**: [<code>VectorRenderer</code>](#VectorRenderer)  

* [ConvexPolygonRenderer](#ConvexPolygonRenderer) ⇐ [<code>VectorRenderer</code>](#VectorRenderer)
    * [new ConvexPolygonRenderer(globe)](#new_ConvexPolygonRenderer_new)
    * [.canApply(type, style)](#ConvexPolygonRenderer+canApply) ⇒ <code>boolean</code>
    * [.createProgram(fillShader)](#ConvexPolygonRenderer+createProgram) ⇒ [<code>Program</code>](#Program)
    * [.getProgram(fillShader)](#ConvexPolygonRenderer+getProgram) ⇒ [<code>Program</code>](#Program)
    * [.createBucket(layer, style)](#ConvexPolygonRenderer+createBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.render(renderables, start, end)](#ConvexPolygonRenderer+render)
    * [.findBucket(layer, style)](#VectorRenderer+findBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.generateLevelZero(tile)](#VectorRenderer+generateLevelZero)
    * [.addGeometry(layer, geometry, style)](#VectorRenderer+addGeometry)
    * [.removeGeometry(geometry)](#VectorRenderer+removeGeometry)
    * [.getOrCreateBucket(layer, geometry, style)](#VectorRenderer+getOrCreateBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.addGeometryToTile(layer, geometry, style, tile)](#VectorRenderer+addGeometryToTile)
    * [.removeGeometryFromTile(geometry, tile)](#VectorRenderer+removeGeometryFromTile)

<a name="new_ConvexPolygonRenderer_new"></a>

### new ConvexPolygonRenderer(globe)

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | AbstractGlobe |

<a name="ConvexPolygonRenderer+canApply"></a>

### convexPolygonRenderer.canApply(type, style) ⇒ <code>boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>ConvexPolygonRenderer</code>](#ConvexPolygonRenderer)  
**Returns**: <code>boolean</code> - Is applicable ?  

| Param |
| --- |
| type | 
| style | 

<a name="ConvexPolygonRenderer+createProgram"></a>

### convexPolygonRenderer.createProgram(fillShader) ⇒ [<code>Program</code>](#Program)
Create program from fillShader object

**Kind**: instance method of [<code>ConvexPolygonRenderer</code>](#ConvexPolygonRenderer)  
**Returns**: [<code>Program</code>](#Program) - Program  

| Param |
| --- |
| fillShader | 

<a name="ConvexPolygonRenderer+getProgram"></a>

### convexPolygonRenderer.getProgram(fillShader) ⇒ [<code>Program</code>](#Program)
Get program if known by renderer, create otherwise

**Kind**: instance method of [<code>ConvexPolygonRenderer</code>](#ConvexPolygonRenderer)  
**Returns**: [<code>Program</code>](#Program) - Program  

| Param |
| --- |
| fillShader | 

<a name="ConvexPolygonRenderer+createBucket"></a>

### convexPolygonRenderer.createBucket(layer, style) ⇒ [<code>Bucket</code>](#Bucket)
Create bucket to render a polygon

**Kind**: instance method of [<code>ConvexPolygonRenderer</code>](#ConvexPolygonRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="ConvexPolygonRenderer+render"></a>

### convexPolygonRenderer.render(renderables, start, end)
Render all the POIs

**Kind**: instance method of [<code>ConvexPolygonRenderer</code>](#ConvexPolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| renderables |  |  |
| start | <code>Integer</code> | Start index |
| end | <code>Integer</code> | End index |

<a name="VectorRenderer+findBucket"></a>

### convexPolygonRenderer.findBucket(layer, style) ⇒ [<code>Bucket</code>](#Bucket)
Find a compatible bucket

**Kind**: instance method of [<code>ConvexPolygonRenderer</code>](#ConvexPolygonRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="VectorRenderer+generateLevelZero"></a>

### convexPolygonRenderer.generateLevelZero(tile)
Generate the level zero for a tile

**Kind**: instance method of [<code>ConvexPolygonRenderer</code>](#ConvexPolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRenderer+addGeometry"></a>

### convexPolygonRenderer.addGeometry(layer, geometry, style)
Add a geometry to a vector renderer

**Kind**: instance method of [<code>ConvexPolygonRenderer</code>](#ConvexPolygonRenderer)  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRenderer+removeGeometry"></a>

### convexPolygonRenderer.removeGeometry(geometry)
Remove a geometry from a vector renderer

**Kind**: instance method of [<code>ConvexPolygonRenderer</code>](#ConvexPolygonRenderer)  

| Param |
| --- |
| geometry | 

<a name="VectorRenderer+getOrCreateBucket"></a>

### convexPolygonRenderer.getOrCreateBucket(layer, geometry, style) ⇒ [<code>Bucket</code>](#Bucket)
Get or create a bucket for the given configuration

**Kind**: instance method of [<code>ConvexPolygonRenderer</code>](#ConvexPolygonRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRenderer+addGeometryToTile"></a>

### convexPolygonRenderer.addGeometryToTile(layer, geometry, style, tile)
Add a geometry to a tile

**Kind**: instance method of [<code>ConvexPolygonRenderer</code>](#ConvexPolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| layer |  |  |
| geometry |  |  |
| style |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRenderer+removeGeometryFromTile"></a>

### convexPolygonRenderer.removeGeometryFromTile(geometry, tile)
Remove a geometry from a tile

**Kind**: instance method of [<code>ConvexPolygonRenderer</code>](#ConvexPolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| geometry |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="DynamicImage"></a>

## DynamicImage
DynamicImage constructor

**Kind**: global class  

* [DynamicImage](#DynamicImage)
    * [new DynamicImage(renderContext, pixels, format, dataType, width, height, options)](#new_DynamicImage_new)
    * [.computeMinMax(pixels)](#DynamicImage+computeMinMax)
    * [.updateColormap(transferFn, colormap, inverse)](#DynamicImage+updateColormap)
    * [.dispose()](#DynamicImage+dispose)

<a name="new_DynamicImage_new"></a>

### new DynamicImage(renderContext, pixels, format, dataType, width, height, options)

| Param |
| --- |
| renderContext | 
| pixels | 
| format | 
| dataType | 
| width | 
| height | 
| options | 

<a name="DynamicImage+computeMinMax"></a>

### dynamicImage.computeMinMax(pixels)
Compute min/max of fits data

**Kind**: instance method of [<code>DynamicImage</code>](#DynamicImage)  

| Param | Description |
| --- | --- |
| pixels | Fits data |

<a name="DynamicImage+updateColormap"></a>

### dynamicImage.updateColormap(transferFn, colormap, inverse)
Update colormap of current image

**Kind**: instance method of [<code>DynamicImage</code>](#DynamicImage)  

| Param | Description |
| --- | --- |
| transferFn | Transfer function("linear", "log", "sqrt", "pow2", "asin") |
| colormap | Colormap("grey", "rainbow", "fire", "stern", "eosb") |
| inverse | Boolean indicating if colormap is inversed |

<a name="DynamicImage+dispose"></a>

### dynamicImage.dispose()
Dispose textures

**Kind**: instance method of [<code>DynamicImage</code>](#DynamicImage)  
<a name="FeatureOverlayManager"></a>

## FeatureOverlayManager
FeatureOverlayManager constructor

**Kind**: global class  
<a name="FeatureOverlayManager+createOverlayTexture"></a>

### featureOverlayManager.createOverlayTexture(extent) ⇒
Create an overlay texture

**Kind**: instance method of [<code>FeatureOverlayManager</code>](#FeatureOverlayManager)  
**Returns**: Texture  

| Param |
| --- |
| extent | 

<a name="FeatureStyle"></a>

## FeatureStyle
The style to display a Feature

**Kind**: global class  

* [FeatureStyle](#FeatureStyle)
    * [new FeatureStyle(style)](#new_FeatureStyle_new)
    * _instance_
        * [.getExtrusionScale()](#FeatureStyle+getExtrusionScale) ⇒ <code>float</code>
        * [.setExtrusionScale(value)](#FeatureStyle+setExtrusionScale)
    * _static_
        * [.fromStringToColor(color_string)](#FeatureStyle.fromStringToColor) ⇒ <code>Array.&lt;float&gt;</code>
        * [.fromColorToString(color)](#FeatureStyle.fromColorToString) ⇒ <code>String</code>

<a name="new_FeatureStyle_new"></a>

### new FeatureStyle(style)

| Param | Type | Description |
| --- | --- | --- |
| style | <code>JSON</code> | an object containing the following style properties      <ul>      <li>strokeColor : the color for line, or polygon outline</li>      <li>strokeWidth : the width of a line</li>      <li>fillColor : the color for solid polygon or point</li>      <li>fillTextureUrl : the texture for solid polygon</li>      <li>iconUrl : the icon to be used for point</li>      <li>pointMaxSize : maximum size (in meter) for a point</li>      <li>extrusionScale : extrusion scale (in meter)</li>      </ul> |

<a name="FeatureStyle+getExtrusionScale"></a>

### featureStyle.getExtrusionScale() ⇒ <code>float</code>
Get extrusion scale

**Kind**: instance method of [<code>FeatureStyle</code>](#FeatureStyle)  
**Returns**: <code>float</code> - Extrusion scale  
<a name="FeatureStyle+setExtrusionScale"></a>

### featureStyle.setExtrusionScale(value)
Set extrusion scale

**Kind**: instance method of [<code>FeatureStyle</code>](#FeatureStyle)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>float</code> | Extrusion scale |

<a name="FeatureStyle.fromStringToColor"></a>

### FeatureStyle.fromStringToColor(color_string) ⇒ <code>Array.&lt;float&gt;</code>
Convert a color from a string to RGB

**Kind**: static method of [<code>FeatureStyle</code>](#FeatureStyle)  
**Returns**: <code>Array.&lt;float&gt;</code> - array with [r,g,b,alpha]  

| Param | Type | Description |
| --- | --- | --- |
| color_string | <code>String</code> | Color string |

<a name="FeatureStyle.fromColorToString"></a>

### FeatureStyle.fromColorToString(color) ⇒ <code>String</code>
Convert an internal color to a string based color representation

**Kind**: static method of [<code>FeatureStyle</code>](#FeatureStyle)  
**Returns**: <code>String</code> - Color string  

| Param | Type | Description |
| --- | --- | --- |
| color | <code>Array.&lt;float&gt;</code> | array with [r,g,b] |

<a name="Plane"></a>

## Plane
Plane constructor

**Kind**: global class  

* [Plane](#Plane)
    * [.init(v1, v2, v3)](#Plane+init)
    * [.transform(matrix)](#Plane+transform)
    * [.intersectSphere(center, radius)](#Plane+intersectSphere) ⇒ <code>Integer</code>
    * [.distance(point)](#Plane+distance) ⇒ <code>Float</code>
    * [.intersectBoundingBox(bbox)](#Plane+intersectBoundingBox) ⇒ <code>Integer</code>

<a name="Plane+init"></a>

### plane.init(v1, v2, v3)
Plane init from 3 points

**Kind**: instance method of [<code>Plane</code>](#Plane)  

| Param | Description |
| --- | --- |
| v1 | Point 1 |
| v2 | Point 2 |
| v3 | Point 3 |

<a name="Plane+transform"></a>

### plane.transform(matrix)
Transform the plane with the given matrix

**Kind**: instance method of [<code>Plane</code>](#Plane)  

| Param | Description |
| --- | --- |
| matrix | Transformation matrix |

<a name="Plane+intersectSphere"></a>

### plane.intersectSphere(center, radius) ⇒ <code>Integer</code>
Intersection test between plane and bounding sphere.

**Kind**: instance method of [<code>Plane</code>](#Plane)  
**Returns**: <code>Integer</code> - <ul>
  <li>1 if the bounding sphere is completely above plane,</li>
  <li>0 if the bounding sphere intersects the plane,</li>
  <li>-1 if the bounding sphere is completely below the plane.</li>
</ul>  

| Param | Description |
| --- | --- |
| center | Center |
| radius | Radius |

<a name="Plane+distance"></a>

### plane.distance(point) ⇒ <code>Float</code>
Return the distance between a point and the plane

**Kind**: instance method of [<code>Plane</code>](#Plane)  
**Returns**: <code>Float</code> - Distance  

| Param | Description |
| --- | --- |
| point | Point |

<a name="Plane+intersectBoundingBox"></a>

### plane.intersectBoundingBox(bbox) ⇒ <code>Integer</code>
Intersection test between plane and bounding box.

**Kind**: instance method of [<code>Plane</code>](#Plane)  
**Returns**: <code>Integer</code> - <ul>
  <li>1 if the bbox is completely above plane,</li>
  <li>0 if the bbox intersects the plane,</li>
  <li>-1 if the bbox is completely below the plane.</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| bbox | [<code>BoundingBox</code>](#BoundingBox) | Bounding box |

<a name="Frustum"></a>

## Frustum
Frustum constructor

**Kind**: global class  

* [Frustum](#Frustum)
    * [.compute(projectionMatrix)](#Frustum+compute)
    * [.transform(frustum, matrix)](#Frustum+transform)
    * [.inverseTransform(frustum, matrix)](#Frustum+inverseTransform)
    * [.containsSphere(center, radius)](#Frustum+containsSphere) ⇒ <code>Integer</code>
    * [.containsBoundingBox(bbox)](#Frustum+containsBoundingBox) ⇒ <code>boolean</code>

<a name="Frustum+compute"></a>

### frustum.compute(projectionMatrix)
Compute the frustum from the given projection matrix

**Kind**: instance method of [<code>Frustum</code>](#Frustum)  

| Param | Description |
| --- | --- |
| projectionMatrix | Projection matrix |

<a name="Frustum+transform"></a>

### frustum.transform(frustum, matrix)
Transform the frustum with the given matrix

**Kind**: instance method of [<code>Frustum</code>](#Frustum)  

| Param | Description |
| --- | --- |
| frustum |  |
| matrix | Matrix |

<a name="Frustum+inverseTransform"></a>

### frustum.inverseTransform(frustum, matrix)
Inverse transform the frustum with the given matrix

**Kind**: instance method of [<code>Frustum</code>](#Frustum)  

| Param | Description |
| --- | --- |
| frustum |  |
| matrix | Matrix |

<a name="Frustum+containsSphere"></a>

### frustum.containsSphere(center, radius) ⇒ <code>Integer</code>
Intersection test between frustum and bounding sphere.

**Kind**: instance method of [<code>Frustum</code>](#Frustum)  
**Returns**: <code>Integer</code> - <ul>
  <li>1 if the bounding sphere is completely inside the frustum,</li>
  <li>0 if the bounding sphere intersects the frustum,</li>
  <li>-1 if the bounding sphere is completely outside the frustum.</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| center | <code>Array</code> | Center |
| radius | <code>Float</code> | Radius |

<a name="Frustum+containsBoundingBox"></a>

### frustum.containsBoundingBox(bbox) ⇒ <code>boolean</code>
Test if the frustum contains the given bounding box

**Kind**: instance method of [<code>Frustum</code>](#Frustum)  
**Returns**: <code>boolean</code> - Contains ?  

| Param | Type | Description |
| --- | --- | --- |
| bbox | [<code>BoundingBox</code>](#BoundingBox) | Bounding box |

<a name="GeoBound"></a>

## GeoBound
Geo Bound

**Kind**: global class  

* [GeoBound](#GeoBound)
    * [new GeoBound(w, s, e, n)](#new_GeoBound_new)
    * [.getCenter()](#GeoBound+getCenter) ⇒ <code>Array.&lt;float&gt;</code>
    * [.getNorth()](#GeoBound+getNorth) ⇒ <code>float</code>
    * [.setNorth(val)](#GeoBound+setNorth)
    * [.getSouth()](#GeoBound+getSouth) ⇒ <code>float</code>
    * [.setSouth(val)](#GeoBound+setSouth)
    * [.getWest()](#GeoBound+getWest) ⇒ <code>float</code>
    * [.setWest(val)](#GeoBound+setWest)
    * [.getEast()](#GeoBound+getEast) ⇒ <code>float</code>
    * [.setEast(val)](#GeoBound+setEast)
    * [.computeFromCoordinates(coordinates)](#GeoBound+computeFromCoordinates)
    * [.isPointInside(point)](#GeoBound+isPointInside) ⇒ <code>Boolean</code>
    * [.intersects(geoBound)](#GeoBound+intersects) ⇒ <code>Boolean</code>
    * [.intersectsGeometry(geometry)](#GeoBound+intersectsGeometry) ⇒ <code>Boolean</code>

<a name="new_GeoBound_new"></a>

### new GeoBound(w, s, e, n)

| Param | Type | Description |
| --- | --- | --- |
| w | <code>float</code> | West |
| s | <code>float</code> | South |
| e | <code>float</code> | East |
| n | <code>float</code> | North |

<a name="GeoBound+getCenter"></a>

### geoBound.getCenter() ⇒ <code>Array.&lt;float&gt;</code>
Get geo center

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  
**Returns**: <code>Array.&lt;float&gt;</code> - Geo center as array of 2 float  
<a name="GeoBound+getNorth"></a>

### geoBound.getNorth() ⇒ <code>float</code>
Get North

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  
**Returns**: <code>float</code> - North  
<a name="GeoBound+setNorth"></a>

### geoBound.setNorth(val)
Set North

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  

| Param | Type |
| --- | --- |
| val | <code>float</code> | 

<a name="GeoBound+getSouth"></a>

### geoBound.getSouth() ⇒ <code>float</code>
Get South

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  
**Returns**: <code>float</code> - South  
<a name="GeoBound+setSouth"></a>

### geoBound.setSouth(val)
Set South

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  

| Param | Type |
| --- | --- |
| val | <code>float</code> | 

<a name="GeoBound+getWest"></a>

### geoBound.getWest() ⇒ <code>float</code>
Get West

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  
**Returns**: <code>float</code> - West  
<a name="GeoBound+setWest"></a>

### geoBound.setWest(val)
Set West

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  

| Param | Type |
| --- | --- |
| val | <code>float</code> | 

<a name="GeoBound+getEast"></a>

### geoBound.getEast() ⇒ <code>float</code>
Get East

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  
**Returns**: <code>float</code> - East  
<a name="GeoBound+setEast"></a>

### geoBound.setEast(val)
Set East

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  

| Param | Type |
| --- | --- |
| val | <code>float</code> | 

<a name="GeoBound+computeFromCoordinates"></a>

### geoBound.computeFromCoordinates(coordinates)
Compute the geo bound from coordinates

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  

| Param | Type | Description |
| --- | --- | --- |
| coordinates | <code>Array.&lt;Array.&lt;float&gt;&gt;</code> | Coordinates as bi-dimensionnal array of float |

<a name="GeoBound+isPointInside"></a>

### geoBound.isPointInside(point) ⇒ <code>Boolean</code>
Check if a point is inside the given bound

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  
**Returns**: <code>Boolean</code> - return the test  

| Param | Type | Description |
| --- | --- | --- |
| point | <code>Array</code> | The point |

<a name="GeoBound+intersects"></a>

### geoBound.intersects(geoBound) ⇒ <code>Boolean</code>
Intersects this geo bound with another one

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  
**Returns**: <code>Boolean</code> - Intersects ?  

| Param | Type | Description |
| --- | --- | --- |
| geoBound | [<code>GeoBound</code>](#GeoBound) | Geo bound |

<a name="GeoBound+intersectsGeometry"></a>

### geoBound.intersectsGeometry(geometry) ⇒ <code>Boolean</code>
Intersects this geo bound with GeoJSON geometry

**Kind**: instance method of [<code>GeoBound</code>](#GeoBound)  
**Returns**: <code>Boolean</code> - Intersects ?  

| Param | Type | Description |
| --- | --- | --- |
| geometry | <code>JSON</code> | GeoJSON geometry |

<a name="GroundOverlayRenderer"></a>

## GroundOverlayRenderer
GroundOverlayRenderer constructor

**Kind**: global class  
<a name="new_GroundOverlayRenderer_new"></a>

### new GroundOverlayRenderer(tileManager)

| Param | Type | Description |
| --- | --- | --- |
| tileManager | <code>TileManager</code> | Tile manager |

<a name="LineRenderer"></a>

## LineRenderer
Basic renderer to animate lines with gradient color texture

**Kind**: global class  

* [LineRenderer](#LineRenderer)
    * [new LineRenderer(globe)](#new_LineRenderer_new)
    * [new LineRenderer(bucket)](#new_LineRenderer_new)
    * [.generateTexture(palette)](#LineRenderer+generateTexture)
    * [.render(renderables, start, end)](#LineRenderer+render)
    * [.canApply()](#LineRenderer+canApply) ⇒ <code>Boolean</code>
    * [.createBucket(layer, style)](#LineRenderer+createBucket) ⇒ [<code>LineBucket</code>](#LineBucket)

<a name="new_LineRenderer_new"></a>

### new LineRenderer(globe)

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | AbstractGlobe |

<a name="new_LineRenderer_new"></a>

### new LineRenderer(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="LineRenderer+generateTexture"></a>

### lineRenderer.generateTexture(palette)
Generate color texture from palette
The generated gradient is of type : start color -> middle color -> start color

**Kind**: instance method of [<code>LineRenderer</code>](#LineRenderer)  

| Param |
| --- |
| palette | 

<a name="LineRenderer+render"></a>

### lineRenderer.render(renderables, start, end)
Render all the polygons

**Kind**: instance method of [<code>LineRenderer</code>](#LineRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| renderables |  |  |
| start | <code>Integer</code> | Start index |
| end | <code>Integer</code> | End index |

<a name="LineRenderer+canApply"></a>

### lineRenderer.canApply() ⇒ <code>Boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>LineRenderer</code>](#LineRenderer)  
**Returns**: <code>Boolean</code> - Can apply ?  
<a name="LineRenderer+createBucket"></a>

### lineRenderer.createBucket(layer, style) ⇒ [<code>LineBucket</code>](#LineBucket)
Create a bucket

**Kind**: instance method of [<code>LineRenderer</code>](#LineRenderer)  
**Returns**: [<code>LineBucket</code>](#LineBucket) - Line bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="LineRenderable"></a>

## LineRenderable ⇐ [<code>BatchRenderable</code>](#BatchRenderable)
Renderable constructor for Line

**Kind**: global class  
**Extends**: [<code>BatchRenderable</code>](#BatchRenderable)  

* [LineRenderable](#LineRenderable) ⇐ [<code>BatchRenderable</code>](#BatchRenderable)
    * [new LineRenderable(bucket)](#new_LineRenderable_new)
    * [.build(geometry)](#LineRenderable+build)
    * [.remove(geometry)](#BatchRenderable+remove)
    * [.add(geometry, tile)](#BatchRenderable+add)
    * [.dispose(renderContext)](#BatchRenderable+dispose)
    * [.bindBuffers(renderContext)](#BatchRenderable+bindBuffers)

<a name="new_LineRenderable_new"></a>

### new LineRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="LineRenderable+build"></a>

### lineRenderable.build(geometry)
Build vertices and indices for the given geometry

**Kind**: instance method of [<code>LineRenderable</code>](#LineRenderable)  

| Param |
| --- |
| geometry | 

<a name="BatchRenderable+remove"></a>

### lineRenderable.remove(geometry)
Remove a geometry from the renderable

**Kind**: instance method of [<code>LineRenderable</code>](#LineRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| geometry | <code>JSON</code> | Geometry |

<a name="BatchRenderable+add"></a>

### lineRenderable.add(geometry, tile)
Add a feature to the renderable

**Kind**: instance method of [<code>LineRenderable</code>](#LineRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| geometry | <code>JSON</code> | Geometry |
| tile | <code>?</code> | Tile |

<a name="BatchRenderable+dispose"></a>

### lineRenderable.dispose(renderContext)
Dispose graphics data

**Kind**: instance method of [<code>LineRenderable</code>](#LineRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| renderContext | <code>renderContext</code> | Render context |

<a name="BatchRenderable+bindBuffers"></a>

### lineRenderable.bindBuffers(renderContext)
Must be call before rendering

**Kind**: instance method of [<code>LineRenderable</code>](#LineRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| renderContext | <code>renderContext</code> | Render context |

<a name="LineBucket"></a>

## LineBucket
Bucket constructor for LineRenderer

**Kind**: global class  

* [LineBucket](#LineBucket)
    * [new LineBucket(layer, style)](#new_LineBucket_new)
    * [.createRenderable()](#LineBucket+createRenderable)
    * [.is Compatible(style)](#LineBucket+is Compatible) ⇒ <code>Boolean</code>

<a name="new_LineBucket_new"></a>

### new LineBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="LineBucket+createRenderable"></a>

### lineBucket.createRenderable()
Create a renderable for this bucket

**Kind**: instance method of [<code>LineBucket</code>](#LineBucket)  
<a name="LineBucket+is Compatible"></a>

### lineBucket.is Compatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>LineBucket</code>](#LineBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="LineRenderer"></a>

## LineRenderer ⇐ <code>TiledVectorRenderable</code>
LineStringRenderable manages lineString data to be rendered on a tile.

**Kind**: global class  
**Extends**: <code>TiledVectorRenderable</code>  

* [LineRenderer](#LineRenderer) ⇐ <code>TiledVectorRenderable</code>
    * [new LineRenderer(globe)](#new_LineRenderer_new)
    * [new LineRenderer(bucket)](#new_LineRenderer_new)
    * [.generateTexture(palette)](#LineRenderer+generateTexture)
    * [.render(renderables, start, end)](#LineRenderer+render)
    * [.canApply()](#LineRenderer+canApply) ⇒ <code>Boolean</code>
    * [.createBucket(layer, style)](#LineRenderer+createBucket) ⇒ [<code>LineBucket</code>](#LineBucket)

<a name="new_LineRenderer_new"></a>

### new LineRenderer(globe)

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | AbstractGlobe |

<a name="new_LineRenderer_new"></a>

### new LineRenderer(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="LineRenderer+generateTexture"></a>

### lineRenderer.generateTexture(palette)
Generate color texture from palette
The generated gradient is of type : start color -> middle color -> start color

**Kind**: instance method of [<code>LineRenderer</code>](#LineRenderer)  

| Param |
| --- |
| palette | 

<a name="LineRenderer+render"></a>

### lineRenderer.render(renderables, start, end)
Render all the polygons

**Kind**: instance method of [<code>LineRenderer</code>](#LineRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| renderables |  |  |
| start | <code>Integer</code> | Start index |
| end | <code>Integer</code> | End index |

<a name="LineRenderer+canApply"></a>

### lineRenderer.canApply() ⇒ <code>Boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>LineRenderer</code>](#LineRenderer)  
**Returns**: <code>Boolean</code> - Can apply ?  
<a name="LineRenderer+createBucket"></a>

### lineRenderer.createBucket(layer, style) ⇒ [<code>LineBucket</code>](#LineBucket)
Create a bucket

**Kind**: instance method of [<code>LineRenderer</code>](#LineRenderer)  
**Returns**: [<code>LineBucket</code>](#LineBucket) - Line bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="LineStringRenderer"></a>

## LineStringRenderer ⇐ <code>TiledVectorRenderer</code>
LineStringRenderer manages lineString data to be rendered on a tile.

**Kind**: global class  
**Extends**: <code>TiledVectorRenderer</code>  

* [LineStringRenderer](#LineStringRenderer) ⇐ <code>TiledVectorRenderer</code>
    * [new LineStringRenderer(planet)](#new_LineStringRenderer_new)
    * [.canApply(type, style)](#LineStringRenderer+canApply) ⇒ <code>Boolean</code>
    * [.createBucket(layer, style)](#LineStringRenderer+createBucket) ⇒ [<code>LineStringBucket</code>](#LineStringBucket)

<a name="new_LineStringRenderer_new"></a>

### new LineStringRenderer(planet)

| Param | Type | Description |
| --- | --- | --- |
| planet | <code>Planet</code> | Planet |

<a name="LineStringRenderer+canApply"></a>

### lineStringRenderer.canApply(type, style) ⇒ <code>Boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>LineStringRenderer</code>](#LineStringRenderer)  
**Returns**: <code>Boolean</code> - Can apply ?  

| Param |
| --- |
| type | 
| style | 

<a name="LineStringRenderer+createBucket"></a>

### lineStringRenderer.createBucket(layer, style) ⇒ [<code>LineStringBucket</code>](#LineStringBucket)
Get or create a bucket to store a feature with the given style

**Kind**: instance method of [<code>LineStringRenderer</code>](#LineStringRenderer)  
**Returns**: [<code>LineStringBucket</code>](#LineStringBucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="LineStringBucket"></a>

## LineStringBucket
Bucket constructor for LineStringRenderer

**Kind**: global class  

* [LineStringBucket](#LineStringBucket)
    * [new LineStringBucket(layer, style)](#new_LineStringBucket_new)
    * [.createRenderable()](#LineStringBucket+createRenderable) ⇒ <code>LineStringRenderable</code>
    * [.isCompatible(style)](#LineStringBucket+isCompatible) ⇒ <code>Boolean</code>

<a name="new_LineStringBucket_new"></a>

### new LineStringBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="LineStringBucket+createRenderable"></a>

### lineStringBucket.createRenderable() ⇒ <code>LineStringRenderable</code>
Create a renderable for this bucket

**Kind**: instance method of [<code>LineStringBucket</code>](#LineStringBucket)  
**Returns**: <code>LineStringRenderable</code> - Renderable  
<a name="LineStringBucket+isCompatible"></a>

### lineStringBucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>LineStringBucket</code>](#LineStringBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="PlanetPolygonRenderable"></a>

## PlanetPolygonRenderable ⇐ <code>TiledVectorRenderable</code>
PlanetPolygonRenderable constructor

**Kind**: global class  
**Extends**: <code>TiledVectorRenderable</code>  

* [PlanetPolygonRenderable](#PlanetPolygonRenderable) ⇐ <code>TiledVectorRenderable</code>
    * [new PlanetPolygonRenderable(bucket)](#new_PlanetPolygonRenderable_new)
    * [.buildVerticesAndIndices(tile, coords)](#PlanetPolygonRenderable+buildVerticesAndIndices)

<a name="new_PlanetPolygonRenderable_new"></a>

### new PlanetPolygonRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="PlanetPolygonRenderable+buildVerticesAndIndices"></a>

### planetPolygonRenderable.buildVerticesAndIndices(tile, coords)
Build vertices and indices from the coordinates.
Clamp a line string on a tile

**Kind**: instance method of [<code>PlanetPolygonRenderable</code>](#PlanetPolygonRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |
| coords |  |  |

<a name="PlanetPolygonRenderer"></a>

## PlanetPolygonRenderer ⇐ <code>TiledVectorRenderer</code>
PlanetPolygonRenderer constructor

**Kind**: global class  
**Extends**: <code>TiledVectorRenderer</code>  

* [PlanetPolygonRenderer](#PlanetPolygonRenderer) ⇐ <code>TiledVectorRenderer</code>
    * [new PlanetPolygonRenderer(globe)](#new_PlanetPolygonRenderer_new)
    * [.canApply(type, style)](#PlanetPolygonRenderer+canApply) ⇒ <code>Boolean</code>
    * [.createBucket(layer, style)](#PlanetPolygonRenderer+createBucket) ⇒ [<code>PlanetPolygonBucket</code>](#PlanetPolygonBucket)

<a name="new_PlanetPolygonRenderer_new"></a>

### new PlanetPolygonRenderer(globe)

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | AbstractGlobe |

<a name="PlanetPolygonRenderer+canApply"></a>

### planetPolygonRenderer.canApply(type, style) ⇒ <code>Boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>PlanetPolygonRenderer</code>](#PlanetPolygonRenderer)  
**Returns**: <code>Boolean</code> - Can apply ?  

| Param |
| --- |
| type | 
| style | 

<a name="PlanetPolygonRenderer+createBucket"></a>

### planetPolygonRenderer.createBucket(layer, style) ⇒ [<code>PlanetPolygonBucket</code>](#PlanetPolygonBucket)
Get or create a bucket to store a feature with the given style

**Kind**: instance method of [<code>PlanetPolygonRenderer</code>](#PlanetPolygonRenderer)  
**Returns**: [<code>PlanetPolygonBucket</code>](#PlanetPolygonBucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="PlanetPolygonBucket"></a>

## PlanetPolygonBucket ⇐ <code>TiledVectorRenderer</code>
Bucket constructor for PlanetPolygonRenderer

**Kind**: global class  
**Extends**: <code>TiledVectorRenderer</code>  

* [PlanetPolygonBucket](#PlanetPolygonBucket) ⇐ <code>TiledVectorRenderer</code>
    * [new PlanetPolygonBucket(layer, style)](#new_PlanetPolygonBucket_new)
    * [.createRenderable()](#PlanetPolygonBucket+createRenderable) ⇒ [<code>PlanetPolygonRenderable</code>](#PlanetPolygonRenderable)
    * [.isCompatible(style)](#PlanetPolygonBucket+isCompatible) ⇒ <code>Boolean</code>

<a name="new_PlanetPolygonBucket_new"></a>

### new PlanetPolygonBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="PlanetPolygonBucket+createRenderable"></a>

### planetPolygonBucket.createRenderable() ⇒ [<code>PlanetPolygonRenderable</code>](#PlanetPolygonRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>PlanetPolygonBucket</code>](#PlanetPolygonBucket)  
**Returns**: [<code>PlanetPolygonRenderable</code>](#PlanetPolygonRenderable) - Renderable  
<a name="PlanetPolygonBucket+isCompatible"></a>

### planetPolygonBucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>PlanetPolygonBucket</code>](#PlanetPolygonBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="PointRenderer"></a>

## PointRenderer ⇐ [<code>VectorRenderer</code>](#VectorRenderer)
POI Renderer constructor

**Kind**: global class  
**Extends**: [<code>VectorRenderer</code>](#VectorRenderer)  

* [PointRenderer](#PointRenderer) ⇐ [<code>VectorRenderer</code>](#VectorRenderer)
    * [new PointRenderer(globe)](#new_PointRenderer_new)
    * [.createBucket(layer, style)](#PointRenderer+createBucket) ⇒ [<code>PointBucket</code>](#PointBucket)
    * [.render(renderables, start, end)](#PointRenderer+render)
    * [.canApply(type, style)](#PointRenderer+canApply) ⇒ <code>Boolean</code>
    * [.findBucket(layer, style)](#VectorRenderer+findBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.generateLevelZero(tile)](#VectorRenderer+generateLevelZero)
    * [.addGeometry(layer, geometry, style)](#VectorRenderer+addGeometry)
    * [.removeGeometry(geometry)](#VectorRenderer+removeGeometry)
    * [.getOrCreateBucket(layer, geometry, style)](#VectorRenderer+getOrCreateBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.addGeometryToTile(layer, geometry, style, tile)](#VectorRenderer+addGeometryToTile)
    * [.removeGeometryFromTile(geometry, tile)](#VectorRenderer+removeGeometryFromTile)

<a name="new_PointRenderer_new"></a>

### new PointRenderer(globe)

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | AbstractGlobe |

<a name="PointRenderer+createBucket"></a>

### pointRenderer.createBucket(layer, style) ⇒ [<code>PointBucket</code>](#PointBucket)
Create bucket to render a point

**Kind**: instance method of [<code>PointRenderer</code>](#PointRenderer)  
**Returns**: [<code>PointBucket</code>](#PointBucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="PointRenderer+render"></a>

### pointRenderer.render(renderables, start, end)
Render all the POIs

**Kind**: instance method of [<code>PointRenderer</code>](#PointRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| renderables |  |  |
| start | <code>Integer</code> | Start index |
| end | <code>Integer</code> | End index |

<a name="PointRenderer+canApply"></a>

### pointRenderer.canApply(type, style) ⇒ <code>Boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>PointRenderer</code>](#PointRenderer)  
**Returns**: <code>Boolean</code> - Can apply ?  

| Param |
| --- |
| type | 
| style | 

<a name="VectorRenderer+findBucket"></a>

### pointRenderer.findBucket(layer, style) ⇒ [<code>Bucket</code>](#Bucket)
Find a compatible bucket

**Kind**: instance method of [<code>PointRenderer</code>](#PointRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="VectorRenderer+generateLevelZero"></a>

### pointRenderer.generateLevelZero(tile)
Generate the level zero for a tile

**Kind**: instance method of [<code>PointRenderer</code>](#PointRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRenderer+addGeometry"></a>

### pointRenderer.addGeometry(layer, geometry, style)
Add a geometry to a vector renderer

**Kind**: instance method of [<code>PointRenderer</code>](#PointRenderer)  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRenderer+removeGeometry"></a>

### pointRenderer.removeGeometry(geometry)
Remove a geometry from a vector renderer

**Kind**: instance method of [<code>PointRenderer</code>](#PointRenderer)  

| Param |
| --- |
| geometry | 

<a name="VectorRenderer+getOrCreateBucket"></a>

### pointRenderer.getOrCreateBucket(layer, geometry, style) ⇒ [<code>Bucket</code>](#Bucket)
Get or create a bucket for the given configuration

**Kind**: instance method of [<code>PointRenderer</code>](#PointRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRenderer+addGeometryToTile"></a>

### pointRenderer.addGeometryToTile(layer, geometry, style, tile)
Add a geometry to a tile

**Kind**: instance method of [<code>PointRenderer</code>](#PointRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| layer |  |  |
| geometry |  |  |
| style |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRenderer+removeGeometryFromTile"></a>

### pointRenderer.removeGeometryFromTile(geometry, tile)
Remove a geometry from a tile

**Kind**: instance method of [<code>PointRenderer</code>](#PointRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| geometry |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="PointRenderable"></a>

## PointRenderable
Renderable constructor for Point

**Kind**: global class  

* [PointRenderable](#PointRenderable)
    * [new PointRenderable(bucket)](#new_PointRenderable_new)
    * [.add(geometry)](#PointRenderable+add) ⇒ <code>Boolean</code>
    * [.remove(geometry)](#PointRenderable+remove) ⇒ <code>Integer</code>
    * [.dispose(renderContext)](#PointRenderable+dispose)

<a name="new_PointRenderable_new"></a>

### new PointRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="PointRenderable+add"></a>

### pointRenderable.add(geometry) ⇒ <code>Boolean</code>
Add a geometry to the renderable

**Kind**: instance method of [<code>PointRenderable</code>](#PointRenderable)  
**Returns**: <code>Boolean</code> - If the geometry has been successfully added to the renderable  

| Param |
| --- |
| geometry | 

<a name="PointRenderable+remove"></a>

### pointRenderable.remove(geometry) ⇒ <code>Integer</code>
Remove a geometry from the renderable

**Kind**: instance method of [<code>PointRenderable</code>](#PointRenderable)  
**Returns**: <code>Integer</code> - Number of points after remove  

| Param |
| --- |
| geometry | 

<a name="PointRenderable+dispose"></a>

### pointRenderable.dispose(renderContext)
Dispose the renderable

**Kind**: instance method of [<code>PointRenderable</code>](#PointRenderable)  

| Param |
| --- |
| renderContext | 

<a name="PointBucket"></a>

## PointBucket
Bucket constructor for PointRenderer

**Kind**: global class  

* [PointBucket](#PointBucket)
    * [new PointBucket(layer, style)](#new_PointBucket_new)
    * [.createRenderable()](#PointBucket+createRenderable) ⇒ [<code>PointRenderable</code>](#PointRenderable)
    * [.isCompatible(style)](#PointBucket+isCompatible) ⇒ <code>Boolean</code>

<a name="new_PointBucket_new"></a>

### new PointBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="PointBucket+createRenderable"></a>

### pointBucket.createRenderable() ⇒ [<code>PointRenderable</code>](#PointRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>PointBucket</code>](#PointBucket)  
**Returns**: [<code>PointRenderable</code>](#PointRenderable) - Renderable  
<a name="PointBucket+isCompatible"></a>

### pointBucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>PointBucket</code>](#PointBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="PointSpriteRenderer"></a>

## PointSpriteRenderer ⇐ [<code>VectorRenderer</code>](#VectorRenderer)
PointSpriteRenderer constructor

**Kind**: global class  
**Extends**: [<code>VectorRenderer</code>](#VectorRenderer)  

* [PointSpriteRenderer](#PointSpriteRenderer) ⇐ [<code>VectorRenderer</code>](#VectorRenderer)
    * [new PointSpriteRenderer(glonbe)](#new_PointSpriteRenderer_new)
    * [.canApply(type, style)](#PointSpriteRenderer+canApply) ⇒ <code>Boolean</code>
    * [.createBucket(layer, style)](#PointSpriteRenderer+createBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.render(renderables, start, end)](#PointSpriteRenderer+render)
    * [.findBucket(layer, style)](#VectorRenderer+findBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.generateLevelZero(tile)](#VectorRenderer+generateLevelZero)
    * [.addGeometry(layer, geometry, style)](#VectorRenderer+addGeometry)
    * [.removeGeometry(geometry)](#VectorRenderer+removeGeometry)
    * [.getOrCreateBucket(layer, geometry, style)](#VectorRenderer+getOrCreateBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.addGeometryToTile(layer, geometry, style, tile)](#VectorRenderer+addGeometryToTile)
    * [.removeGeometryFromTile(geometry, tile)](#VectorRenderer+removeGeometryFromTile)

<a name="new_PointSpriteRenderer_new"></a>

### new PointSpriteRenderer(glonbe)

| Param | Type | Description |
| --- | --- | --- |
| glonbe | [<code>AbstractGlobe</code>](#AbstractGlobe) | AbstractGlobe |

<a name="PointSpriteRenderer+canApply"></a>

### pointSpriteRenderer.canApply(type, style) ⇒ <code>Boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>PointSpriteRenderer</code>](#PointSpriteRenderer)  
**Returns**: <code>Boolean</code> - Is applicable ?  

| Param |
| --- |
| type | 
| style | 

<a name="PointSpriteRenderer+createBucket"></a>

### pointSpriteRenderer.createBucket(layer, style) ⇒ [<code>Bucket</code>](#Bucket)
Create bucket to render a point

**Kind**: instance method of [<code>PointSpriteRenderer</code>](#PointSpriteRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="PointSpriteRenderer+render"></a>

### pointSpriteRenderer.render(renderables, start, end)
Render

**Kind**: instance method of [<code>PointSpriteRenderer</code>](#PointSpriteRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| renderables |  |  |
| start | <code>Integer</code> | Start index |
| end | <code>Integer</code> | End index |

<a name="VectorRenderer+findBucket"></a>

### pointSpriteRenderer.findBucket(layer, style) ⇒ [<code>Bucket</code>](#Bucket)
Find a compatible bucket

**Kind**: instance method of [<code>PointSpriteRenderer</code>](#PointSpriteRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="VectorRenderer+generateLevelZero"></a>

### pointSpriteRenderer.generateLevelZero(tile)
Generate the level zero for a tile

**Kind**: instance method of [<code>PointSpriteRenderer</code>](#PointSpriteRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRenderer+addGeometry"></a>

### pointSpriteRenderer.addGeometry(layer, geometry, style)
Add a geometry to a vector renderer

**Kind**: instance method of [<code>PointSpriteRenderer</code>](#PointSpriteRenderer)  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRenderer+removeGeometry"></a>

### pointSpriteRenderer.removeGeometry(geometry)
Remove a geometry from a vector renderer

**Kind**: instance method of [<code>PointSpriteRenderer</code>](#PointSpriteRenderer)  

| Param |
| --- |
| geometry | 

<a name="VectorRenderer+getOrCreateBucket"></a>

### pointSpriteRenderer.getOrCreateBucket(layer, geometry, style) ⇒ [<code>Bucket</code>](#Bucket)
Get or create a bucket for the given configuration

**Kind**: instance method of [<code>PointSpriteRenderer</code>](#PointSpriteRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRenderer+addGeometryToTile"></a>

### pointSpriteRenderer.addGeometryToTile(layer, geometry, style, tile)
Add a geometry to a tile

**Kind**: instance method of [<code>PointSpriteRenderer</code>](#PointSpriteRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| layer |  |  |
| geometry |  |  |
| style |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRenderer+removeGeometryFromTile"></a>

### pointSpriteRenderer.removeGeometryFromTile(geometry, tile)
Remove a geometry from a tile

**Kind**: instance method of [<code>PointSpriteRenderer</code>](#PointSpriteRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| geometry |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="Renderable"></a>

## Renderable
Renderable constructor for PointSprite

**Kind**: global class  

* [Renderable](#Renderable)
    * [new Renderable(bucket)](#new_Renderable_new)
    * [new Renderable(bucket)](#new_Renderable_new)
    * [.add()](#Renderable+add) ⇒
    * [.remove(geometry)](#Renderable+remove)
    * [.dispose(renderContext)](#Renderable+dispose)
    * [.add(geometry)](#Renderable+add) ⇒ <code>Boolean</code>
    * [.remove(geometry)](#Renderable+remove)
    * [.dispose(renderContext)](#Renderable+dispose)

<a name="new_Renderable_new"></a>

### new Renderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="new_Renderable_new"></a>

### new Renderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="Renderable+add"></a>

### renderable.add() ⇒
Add the geometry to the renderable

**Kind**: instance method of [<code>Renderable</code>](#Renderable)  
**Returns**: if the geometry has been successfully added to the renderable  
<a name="Renderable+remove"></a>

### renderable.remove(geometry)
Remove the geometry from the renderable

**Kind**: instance method of [<code>Renderable</code>](#Renderable)  

| Param |
| --- |
| geometry | 

<a name="Renderable+dispose"></a>

### renderable.dispose(renderContext)
Dispose the renderable : remove all buffers

**Kind**: instance method of [<code>Renderable</code>](#Renderable)  

| Param |
| --- |
| renderContext | 

<a name="Renderable+add"></a>

### renderable.add(geometry) ⇒ <code>Boolean</code>
Add a geometry to the renderable

**Kind**: instance method of [<code>Renderable</code>](#Renderable)  
**Returns**: <code>Boolean</code> - If the geometry has been successfully added to the renderable  

| Param |
| --- |
| geometry | 

<a name="Renderable+remove"></a>

### renderable.remove(geometry)
Remove a geometry from the renderable

**Kind**: instance method of [<code>Renderable</code>](#Renderable)  

| Param |
| --- |
| geometry | 

<a name="Renderable+dispose"></a>

### renderable.dispose(renderContext)
Dispose the renderable

**Kind**: instance method of [<code>Renderable</code>](#Renderable)  

| Param |
| --- |
| renderContext | 

<a name="Bucket"></a>

## Bucket
Bucket constructor for PointSpriteRenderer

**Kind**: global class  

* [Bucket](#Bucket)
    * [new Bucket(layer, style)](#new_Bucket_new)
    * [new Bucket(layer, style)](#new_Bucket_new)
    * [new Bucket(layer)](#new_Bucket_new)
    * [.isCompatible(style)](#Bucket+isCompatible) ⇒ <code>boolean</code>
    * [.createRenderable()](#Bucket+createRenderable) ⇒ [<code>Renderable</code>](#Renderable)
    * [.createRenderable()](#Bucket+createRenderable) ⇒ [<code>Renderable</code>](#Renderable)
    * [.isCompatible(style)](#Bucket+isCompatible) ⇒ <code>Boolean</code>
    * [.createRenderable()](#Bucket+createRenderable) ⇒ [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)

<a name="new_Bucket_new"></a>

### new Bucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="new_Bucket_new"></a>

### new Bucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="new_Bucket_new"></a>

### new Bucket(layer)

| Param |
| --- |
| layer | 

<a name="Bucket+isCompatible"></a>

### bucket.isCompatible(style) ⇒ <code>boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: <code>boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="Bucket+createRenderable"></a>

### bucket.createRenderable() ⇒ [<code>Renderable</code>](#Renderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: [<code>Renderable</code>](#Renderable) - Renderable  
<a name="Bucket+createRenderable"></a>

### bucket.createRenderable() ⇒ [<code>Renderable</code>](#Renderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: [<code>Renderable</code>](#Renderable) - Renderable  
<a name="Bucket+isCompatible"></a>

### bucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="Bucket+createRenderable"></a>

### bucket.createRenderable() ⇒ [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable) - Renderable  
<a name="PolygonRenderable"></a>

## PolygonRenderable ⇐ <code>TiledVectorRenderable</code>
PolygonRenderable constructor

**Kind**: global class  
**Extends**: <code>TiledVectorRenderable</code>  

* [PolygonRenderable](#PolygonRenderable) ⇐ <code>TiledVectorRenderable</code>
    * [new PolygonRenderable(bucket)](#new_PolygonRenderable_new)
    * [new PolygonRenderable(bucket)](#new_PolygonRenderable_new)
    * [new PolygonRenderable(bucket)](#new_PolygonRenderable_new)
    * [.buildVerticesAndIndices(tile, coordinates)](#PolygonRenderable+buildVerticesAndIndices)
    * [.build(geometry)](#PolygonRenderable+build)
    * [.add(geometry)](#PolygonRenderable+add)
    * [.remove(geometry)](#PolygonRenderable+remove)
    * [.dispose(renderContext)](#PolygonRenderable+dispose)
    * [.bindBuffers(renderContext)](#BatchRenderable+bindBuffers)

<a name="new_PolygonRenderable_new"></a>

### new PolygonRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="new_PolygonRenderable_new"></a>

### new PolygonRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="new_PolygonRenderable_new"></a>

### new PolygonRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="PolygonRenderable+buildVerticesAndIndices"></a>

### polygonRenderable.buildVerticesAndIndices(tile, coordinates)
Clamp a polygon on a tile

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |
| coordinates | <code>Array</code> |  |

<a name="PolygonRenderable+build"></a>

### polygonRenderable.build(geometry)
Add a geometry to the renderbale
Vertex buffer : geometry|extrude
Index buffer : geometry triangles|extrude triangles|lines
Normal buffer : normals.xyz, extrude value as w

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  

| Param |
| --- |
| geometry | 

<a name="PolygonRenderable+add"></a>

### polygonRenderable.add(geometry)
Add polygon to renderer

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  
**Overrides**: [<code>add</code>](#BatchRenderable+add)  

| Param |
| --- |
| geometry | 

<a name="PolygonRenderable+remove"></a>

### polygonRenderable.remove(geometry)
Remove a geometry from the renderable

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  
**Overrides**: [<code>remove</code>](#BatchRenderable+remove)  

| Param |
| --- |
| geometry | 

<a name="PolygonRenderable+dispose"></a>

### polygonRenderable.dispose(renderContext)
Dispose the renderable

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  
**Overrides**: [<code>dispose</code>](#BatchRenderable+dispose)  

| Param |
| --- |
| renderContext | 

<a name="BatchRenderable+bindBuffers"></a>

### polygonRenderable.bindBuffers(renderContext)
Must be call before rendering

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| renderContext | <code>renderContext</code> | Render context |

<a name="PointSet"></a>

## PointSet
PointSet constructor

**Kind**: global class  

* [PointSet](#PointSet)
    * [new PointSet(points)](#new_PointSet_new)
    * [.addPoint(pt)](#PointSet+addPoint)

<a name="new_PointSet_new"></a>

### new PointSet(points)

| Param | Type | Description |
| --- | --- | --- |
| points | <code>Array</code> | Array of points |

<a name="PointSet+addPoint"></a>

### pointSet.addPoint(pt)
Add a point

**Kind**: instance method of [<code>PointSet</code>](#PointSet)  

| Param | Type | Description |
| --- | --- | --- |
| pt | <code>Array</code> | Point as array of 2 float |

<a name="PolygonRenderer"></a>

## PolygonRenderer ⇐ <code>TiledVectorRenderer</code>
PolygonRenderer constructor

**Kind**: global class  
**Extends**: <code>TiledVectorRenderer</code>  

* [PolygonRenderer](#PolygonRenderer) ⇐ <code>TiledVectorRenderer</code>
    * [new PolygonRenderer(planet)](#new_PolygonRenderer_new)
    * [new PolygonRenderer(globe)](#new_PolygonRenderer_new)
    * [.canApply(type, style)](#PolygonRenderer+canApply) ⇒ <code>Boolean</code>
    * [.createBucket(layer, style)](#PolygonRenderer+createBucket) ⇒ [<code>PolygonBucket</code>](#PolygonBucket)
    * [.render(renderables, start, end)](#PolygonRenderer+render)
    * [.canApply(type, style)](#PolygonRenderer+canApply) ⇒ <code>Boolean</code>
    * [.createBucket(layer, style)](#PolygonRenderer+createBucket) ⇒ [<code>PolygonBucket</code>](#PolygonBucket)
    * [.findBucket(layer, style)](#VectorRenderer+findBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.generateLevelZero(tile)](#VectorRenderer+generateLevelZero)
    * [.addGeometry(layer, geometry, style)](#VectorRenderer+addGeometry)
    * [.removeGeometry(geometry)](#VectorRenderer+removeGeometry)
    * [.getOrCreateBucket(layer, geometry, style)](#VectorRenderer+getOrCreateBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.addGeometryToTile(layer, geometry, style, tile)](#VectorRenderer+addGeometryToTile)
    * [.removeGeometryFromTile(geometry, tile)](#VectorRenderer+removeGeometryFromTile)

<a name="new_PolygonRenderer_new"></a>

### new PolygonRenderer(planet)

| Param | Type | Description |
| --- | --- | --- |
| planet | <code>Planet</code> | Planet |

<a name="new_PolygonRenderer_new"></a>

### new PolygonRenderer(globe)

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | AbstractGlobe |

<a name="PolygonRenderer+canApply"></a>

### polygonRenderer.canApply(type, style) ⇒ <code>Boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  
**Returns**: <code>Boolean</code> - Can apply ?  

| Param |
| --- |
| type | 
| style | 

<a name="PolygonRenderer+createBucket"></a>

### polygonRenderer.createBucket(layer, style) ⇒ [<code>PolygonBucket</code>](#PolygonBucket)
Get or create a bucket to store a feature with the given style

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  
**Returns**: [<code>PolygonBucket</code>](#PolygonBucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="PolygonRenderer+render"></a>

### polygonRenderer.render(renderables, start, end)
Render all the polygons

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| renderables |  |  |
| start | <code>Integer</code> | Start index |
| end | <code>Integer</code> | End index |

<a name="PolygonRenderer+canApply"></a>

### polygonRenderer.canApply(type, style) ⇒ <code>Boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  
**Returns**: <code>Boolean</code> - Can apply ?  

| Param |
| --- |
| type | 
| style | 

<a name="PolygonRenderer+createBucket"></a>

### polygonRenderer.createBucket(layer, style) ⇒ [<code>PolygonBucket</code>](#PolygonBucket)
Create a bucket

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  
**Returns**: [<code>PolygonBucket</code>](#PolygonBucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="VectorRenderer+findBucket"></a>

### polygonRenderer.findBucket(layer, style) ⇒ [<code>Bucket</code>](#Bucket)
Find a compatible bucket

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="VectorRenderer+generateLevelZero"></a>

### polygonRenderer.generateLevelZero(tile)
Generate the level zero for a tile

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRenderer+addGeometry"></a>

### polygonRenderer.addGeometry(layer, geometry, style)
Add a geometry to a vector renderer

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRenderer+removeGeometry"></a>

### polygonRenderer.removeGeometry(geometry)
Remove a geometry from a vector renderer

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  

| Param |
| --- |
| geometry | 

<a name="VectorRenderer+getOrCreateBucket"></a>

### polygonRenderer.getOrCreateBucket(layer, geometry, style) ⇒ [<code>Bucket</code>](#Bucket)
Get or create a bucket for the given configuration

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRenderer+addGeometryToTile"></a>

### polygonRenderer.addGeometryToTile(layer, geometry, style, tile)
Add a geometry to a tile

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| layer |  |  |
| geometry |  |  |
| style |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRenderer+removeGeometryFromTile"></a>

### polygonRenderer.removeGeometryFromTile(geometry, tile)
Remove a geometry from a tile

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| geometry |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="PolygonBucket"></a>

## PolygonBucket
PolygonBucket constructor

**Kind**: global class  

* [PolygonBucket](#PolygonBucket)
    * [new PolygonBucket(layer, style)](#new_PolygonBucket_new)
    * [new PolygonBucket(layer, style)](#new_PolygonBucket_new)
    * [new PolygonBucket(layer, style)](#new_PolygonBucket_new)
    * [.createRenderable()](#PolygonBucket+createRenderable) ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
    * [.isCompatible(style)](#PolygonBucket+isCompatible) ⇒ <code>Boolean</code>
    * [.createRenderable()](#PolygonBucket+createRenderable) ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
    * [.isCompatible(style)](#PolygonBucket+isCompatible) ⇒ <code>Boolean</code>
    * [.createRenderable()](#PolygonBucket+createRenderable) ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
    * [.isCompatible(style)](#PolygonBucket+isCompatible) ⇒ <code>Boolean</code>

<a name="new_PolygonBucket_new"></a>

### new PolygonBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="new_PolygonBucket_new"></a>

### new PolygonBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="new_PolygonBucket_new"></a>

### new PolygonBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="PolygonBucket+createRenderable"></a>

### polygonBucket.createRenderable() ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: [<code>PolygonRenderable</code>](#PolygonRenderable) - Renderable  
<a name="PolygonBucket+isCompatible"></a>

### polygonBucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="PolygonBucket+createRenderable"></a>

### polygonBucket.createRenderable() ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: [<code>PolygonRenderable</code>](#PolygonRenderable) - Renderable  
<a name="PolygonBucket+isCompatible"></a>

### polygonBucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="PolygonBucket+createRenderable"></a>

### polygonBucket.createRenderable() ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: [<code>PolygonRenderable</code>](#PolygonRenderable) - Renderable  
<a name="PolygonBucket+isCompatible"></a>

### polygonBucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="PolygonRenderer"></a>

## PolygonRenderer ⇐ [<code>VectorRenderer</code>](#VectorRenderer)
Basic renderer for polygon

**Kind**: global class  
**Extends**: [<code>VectorRenderer</code>](#VectorRenderer)  

* [PolygonRenderer](#PolygonRenderer) ⇐ [<code>VectorRenderer</code>](#VectorRenderer)
    * [new PolygonRenderer(planet)](#new_PolygonRenderer_new)
    * [new PolygonRenderer(globe)](#new_PolygonRenderer_new)
    * [.canApply(type, style)](#PolygonRenderer+canApply) ⇒ <code>Boolean</code>
    * [.createBucket(layer, style)](#PolygonRenderer+createBucket) ⇒ [<code>PolygonBucket</code>](#PolygonBucket)
    * [.render(renderables, start, end)](#PolygonRenderer+render)
    * [.canApply(type, style)](#PolygonRenderer+canApply) ⇒ <code>Boolean</code>
    * [.createBucket(layer, style)](#PolygonRenderer+createBucket) ⇒ [<code>PolygonBucket</code>](#PolygonBucket)
    * [.findBucket(layer, style)](#VectorRenderer+findBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.generateLevelZero(tile)](#VectorRenderer+generateLevelZero)
    * [.addGeometry(layer, geometry, style)](#VectorRenderer+addGeometry)
    * [.removeGeometry(geometry)](#VectorRenderer+removeGeometry)
    * [.getOrCreateBucket(layer, geometry, style)](#VectorRenderer+getOrCreateBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.addGeometryToTile(layer, geometry, style, tile)](#VectorRenderer+addGeometryToTile)
    * [.removeGeometryFromTile(geometry, tile)](#VectorRenderer+removeGeometryFromTile)

<a name="new_PolygonRenderer_new"></a>

### new PolygonRenderer(planet)

| Param | Type | Description |
| --- | --- | --- |
| planet | <code>Planet</code> | Planet |

<a name="new_PolygonRenderer_new"></a>

### new PolygonRenderer(globe)

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | AbstractGlobe |

<a name="PolygonRenderer+canApply"></a>

### polygonRenderer.canApply(type, style) ⇒ <code>Boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  
**Returns**: <code>Boolean</code> - Can apply ?  

| Param |
| --- |
| type | 
| style | 

<a name="PolygonRenderer+createBucket"></a>

### polygonRenderer.createBucket(layer, style) ⇒ [<code>PolygonBucket</code>](#PolygonBucket)
Get or create a bucket to store a feature with the given style

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  
**Returns**: [<code>PolygonBucket</code>](#PolygonBucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="PolygonRenderer+render"></a>

### polygonRenderer.render(renderables, start, end)
Render all the polygons

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| renderables |  |  |
| start | <code>Integer</code> | Start index |
| end | <code>Integer</code> | End index |

<a name="PolygonRenderer+canApply"></a>

### polygonRenderer.canApply(type, style) ⇒ <code>Boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  
**Returns**: <code>Boolean</code> - Can apply ?  

| Param |
| --- |
| type | 
| style | 

<a name="PolygonRenderer+createBucket"></a>

### polygonRenderer.createBucket(layer, style) ⇒ [<code>PolygonBucket</code>](#PolygonBucket)
Create a bucket

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  
**Returns**: [<code>PolygonBucket</code>](#PolygonBucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="VectorRenderer+findBucket"></a>

### polygonRenderer.findBucket(layer, style) ⇒ [<code>Bucket</code>](#Bucket)
Find a compatible bucket

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="VectorRenderer+generateLevelZero"></a>

### polygonRenderer.generateLevelZero(tile)
Generate the level zero for a tile

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRenderer+addGeometry"></a>

### polygonRenderer.addGeometry(layer, geometry, style)
Add a geometry to a vector renderer

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRenderer+removeGeometry"></a>

### polygonRenderer.removeGeometry(geometry)
Remove a geometry from a vector renderer

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  

| Param |
| --- |
| geometry | 

<a name="VectorRenderer+getOrCreateBucket"></a>

### polygonRenderer.getOrCreateBucket(layer, geometry, style) ⇒ [<code>Bucket</code>](#Bucket)
Get or create a bucket for the given configuration

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRenderer+addGeometryToTile"></a>

### polygonRenderer.addGeometryToTile(layer, geometry, style, tile)
Add a geometry to a tile

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| layer |  |  |
| geometry |  |  |
| style |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRenderer+removeGeometryFromTile"></a>

### polygonRenderer.removeGeometryFromTile(geometry, tile)
Remove a geometry from a tile

**Kind**: instance method of [<code>PolygonRenderer</code>](#PolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| geometry |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="PolygonRenderable"></a>

## PolygonRenderable ⇐ [<code>BatchRenderable</code>](#BatchRenderable)
Renderable constructor for Polygon

**Kind**: global class  
**Extends**: [<code>BatchRenderable</code>](#BatchRenderable)  

* [PolygonRenderable](#PolygonRenderable) ⇐ [<code>BatchRenderable</code>](#BatchRenderable)
    * [new PolygonRenderable(bucket)](#new_PolygonRenderable_new)
    * [new PolygonRenderable(bucket)](#new_PolygonRenderable_new)
    * [new PolygonRenderable(bucket)](#new_PolygonRenderable_new)
    * [.buildVerticesAndIndices(tile, coordinates)](#PolygonRenderable+buildVerticesAndIndices)
    * [.build(geometry)](#PolygonRenderable+build)
    * [.add(geometry)](#PolygonRenderable+add)
    * [.remove(geometry)](#PolygonRenderable+remove)
    * [.dispose(renderContext)](#PolygonRenderable+dispose)
    * [.bindBuffers(renderContext)](#BatchRenderable+bindBuffers)

<a name="new_PolygonRenderable_new"></a>

### new PolygonRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="new_PolygonRenderable_new"></a>

### new PolygonRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="new_PolygonRenderable_new"></a>

### new PolygonRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="PolygonRenderable+buildVerticesAndIndices"></a>

### polygonRenderable.buildVerticesAndIndices(tile, coordinates)
Clamp a polygon on a tile

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |
| coordinates | <code>Array</code> |  |

<a name="PolygonRenderable+build"></a>

### polygonRenderable.build(geometry)
Add a geometry to the renderbale
Vertex buffer : geometry|extrude
Index buffer : geometry triangles|extrude triangles|lines
Normal buffer : normals.xyz, extrude value as w

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  

| Param |
| --- |
| geometry | 

<a name="PolygonRenderable+add"></a>

### polygonRenderable.add(geometry)
Add polygon to renderer

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  
**Overrides**: [<code>add</code>](#BatchRenderable+add)  

| Param |
| --- |
| geometry | 

<a name="PolygonRenderable+remove"></a>

### polygonRenderable.remove(geometry)
Remove a geometry from the renderable

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  
**Overrides**: [<code>remove</code>](#BatchRenderable+remove)  

| Param |
| --- |
| geometry | 

<a name="PolygonRenderable+dispose"></a>

### polygonRenderable.dispose(renderContext)
Dispose the renderable

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  
**Overrides**: [<code>dispose</code>](#BatchRenderable+dispose)  

| Param |
| --- |
| renderContext | 

<a name="BatchRenderable+bindBuffers"></a>

### polygonRenderable.bindBuffers(renderContext)
Must be call before rendering

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| renderContext | <code>renderContext</code> | Render context |

<a name="PolygonBucket"></a>

## PolygonBucket
Bucket constructor for PolygonRenderer

**Kind**: global class  

* [PolygonBucket](#PolygonBucket)
    * [new PolygonBucket(layer, style)](#new_PolygonBucket_new)
    * [new PolygonBucket(layer, style)](#new_PolygonBucket_new)
    * [new PolygonBucket(layer, style)](#new_PolygonBucket_new)
    * [.createRenderable()](#PolygonBucket+createRenderable) ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
    * [.isCompatible(style)](#PolygonBucket+isCompatible) ⇒ <code>Boolean</code>
    * [.createRenderable()](#PolygonBucket+createRenderable) ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
    * [.isCompatible(style)](#PolygonBucket+isCompatible) ⇒ <code>Boolean</code>
    * [.createRenderable()](#PolygonBucket+createRenderable) ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
    * [.isCompatible(style)](#PolygonBucket+isCompatible) ⇒ <code>Boolean</code>

<a name="new_PolygonBucket_new"></a>

### new PolygonBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="new_PolygonBucket_new"></a>

### new PolygonBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="new_PolygonBucket_new"></a>

### new PolygonBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="PolygonBucket+createRenderable"></a>

### polygonBucket.createRenderable() ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: [<code>PolygonRenderable</code>](#PolygonRenderable) - Renderable  
<a name="PolygonBucket+isCompatible"></a>

### polygonBucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="PolygonBucket+createRenderable"></a>

### polygonBucket.createRenderable() ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: [<code>PolygonRenderable</code>](#PolygonRenderable) - Renderable  
<a name="PolygonBucket+isCompatible"></a>

### polygonBucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="PolygonBucket+createRenderable"></a>

### polygonBucket.createRenderable() ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: [<code>PolygonRenderable</code>](#PolygonRenderable) - Renderable  
<a name="PolygonBucket+isCompatible"></a>

### polygonBucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="Program"></a>

## Program
Program constructor

**Kind**: global class  

* [Program](#Program)
    * [new Program(renderContext)](#new_Program_new)
    * [.createShader(type, source)](#Program+createShader) ⇒
    * [.createFromSource(vertexSource, fragmentSource)](#Program+createFromSource) ⇒ <code>Boolean</code>
    * [.loadFromFile(vertexFile, fragmentFile)](#Program+loadFromFile) ⇒ <code>Boolean</code>
    * [.apply()](#Program+apply)
    * [.dispose()](#Program+dispose)

<a name="new_Program_new"></a>

### new Program(renderContext)

| Param |
| --- |
| renderContext | 

<a name="Program+createShader"></a>

### program.createShader(type, source) ⇒
Creates a shader of the given type from the given source string

**Kind**: instance method of [<code>Program</code>](#Program)  
**Returns**: Shader  

| Param |
| --- |
| type | 
| source | 

<a name="Program+createFromSource"></a>

### program.createFromSource(vertexSource, fragmentSource) ⇒ <code>Boolean</code>
Create the program from source shaders

**Kind**: instance method of [<code>Program</code>](#Program)  

| Param |
| --- |
| vertexSource | 
| fragmentSource | 

<a name="Program+loadFromFile"></a>

### program.loadFromFile(vertexFile, fragmentFile) ⇒ <code>Boolean</code>
Load from file (must be located on the server)

**Kind**: instance method of [<code>Program</code>](#Program)  

| Param |
| --- |
| vertexFile | 
| fragmentFile | 

<a name="Program+apply"></a>

### program.apply()
Apply the programs

**Kind**: instance method of [<code>Program</code>](#Program)  
<a name="Program+dispose"></a>

### program.dispose()
Dispose the program

**Kind**: instance method of [<code>Program</code>](#Program)  
<a name="RasterOverlayRenderer"></a>

## RasterOverlayRenderer
RasterOverlayRenderer constructor

**Kind**: global class  

* [RasterOverlayRenderer](#RasterOverlayRenderer)
    * [new RasterOverlayRenderer(globe)](#new_RasterOverlayRenderer_new)
    * [.addOverlay(overlay)](#RasterOverlayRenderer+addOverlay)
    * [.removeOverlay(overlay)](#RasterOverlayRenderer+removeOverlay)
    * [.addOverlayToTile(tile, bucket, parentRenderable)](#RasterOverlayRenderer+addOverlayToTile)
    * [.clipPolygonToSide(coord, sign, value, polygon)](#RasterOverlayRenderer+clipPolygonToSide)
    * [.overlayIntersects(bound, overlay)](#RasterOverlayRenderer+overlayIntersects) ⇒ <code>Boolean</code>
    * [.generateLevelZero(tile)](#RasterOverlayRenderer+generateLevelZero)
    * [.requestOverlayTextureForTile(renderable)](#RasterOverlayRenderer+requestOverlayTextureForTile)
    * [.createProgram(customShader)](#RasterOverlayRenderer+createProgram) ⇒ [<code>Program</code>](#Program)
    * [.getProgram(customShader)](#RasterOverlayRenderer+getProgram) ⇒ [<code>Program</code>](#Program)
    * [.render(renderables, start, end)](#RasterOverlayRenderer+render)
    * [.canApply(type, style)](#RasterOverlayRenderer+canApply) ⇒ <code>Boolean</code>

<a name="new_RasterOverlayRenderer_new"></a>

### new RasterOverlayRenderer(globe)

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | AbstractGLobe |

<a name="RasterOverlayRenderer+addOverlay"></a>

### rasterOverlayRenderer.addOverlay(overlay)
Add an overlay into the renderer.
The overlay is added to all loaded tiles.

**Kind**: instance method of [<code>RasterOverlayRenderer</code>](#RasterOverlayRenderer)  

| Param |
| --- |
| overlay | 

<a name="RasterOverlayRenderer+removeOverlay"></a>

### rasterOverlayRenderer.removeOverlay(overlay)
Remove an overlay
The overlay is removed from all loaded tiles.

**Kind**: instance method of [<code>RasterOverlayRenderer</code>](#RasterOverlayRenderer)  

| Param |
| --- |
| overlay | 

<a name="RasterOverlayRenderer+addOverlayToTile"></a>

### rasterOverlayRenderer.addOverlayToTile(tile, bucket, parentRenderable)
Add an overlay into a tile.
Create tile data if needed, and create the renderable for the overlay.

**Kind**: instance method of [<code>RasterOverlayRenderer</code>](#RasterOverlayRenderer)  

| Param |
| --- |
| tile | 
| bucket | 
| parentRenderable | 

<a name="RasterOverlayRenderer+clipPolygonToSide"></a>

### rasterOverlayRenderer.clipPolygonToSide(coord, sign, value, polygon)
Clip polygon to a side (used by bound-overlay intersection)

**Kind**: instance method of [<code>RasterOverlayRenderer</code>](#RasterOverlayRenderer)  

| Param |
| --- |
| coord | 
| sign | 
| value | 
| polygon | 

<a name="RasterOverlayRenderer+overlayIntersects"></a>

### rasterOverlayRenderer.overlayIntersects(bound, overlay) ⇒ <code>Boolean</code>
Check the intersection between a geo bound and an overlay

**Kind**: instance method of [<code>RasterOverlayRenderer</code>](#RasterOverlayRenderer)  
**Returns**: <code>Boolean</code> - Is intersects ?  

| Param |
| --- |
| bound | 
| overlay | 

<a name="RasterOverlayRenderer+generateLevelZero"></a>

### rasterOverlayRenderer.generateLevelZero(tile)
Generate Raster overlay data on the tile.
The method is called by TileManager when a new tile has been generated.

**Kind**: instance method of [<code>RasterOverlayRenderer</code>](#RasterOverlayRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="RasterOverlayRenderer+requestOverlayTextureForTile"></a>

### rasterOverlayRenderer.requestOverlayTextureForTile(renderable)
Request the overlay texture for a tile

**Kind**: instance method of [<code>RasterOverlayRenderer</code>](#RasterOverlayRenderer)  

| Param |
| --- |
| renderable | 

<a name="RasterOverlayRenderer+createProgram"></a>

### rasterOverlayRenderer.createProgram(customShader) ⇒ [<code>Program</code>](#Program)
Create program from customShader object

**Kind**: instance method of [<code>RasterOverlayRenderer</code>](#RasterOverlayRenderer)  
**Returns**: [<code>Program</code>](#Program) - Program  

| Param |
| --- |
| customShader | 

<a name="RasterOverlayRenderer+getProgram"></a>

### rasterOverlayRenderer.getProgram(customShader) ⇒ [<code>Program</code>](#Program)
Get program if known by renderer, create otherwise

**Kind**: instance method of [<code>RasterOverlayRenderer</code>](#RasterOverlayRenderer)  
**Returns**: [<code>Program</code>](#Program) - Program  

| Param |
| --- |
| customShader | 

<a name="RasterOverlayRenderer+render"></a>

### rasterOverlayRenderer.render(renderables, start, end)
Render the raster overlays for the given tiles

**Kind**: instance method of [<code>RasterOverlayRenderer</code>](#RasterOverlayRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| renderables |  |  |
| start | <code>Integer</code> | Start index |
| end | <code>Integer</code> | End index |

<a name="RasterOverlayRenderer+canApply"></a>

### rasterOverlayRenderer.canApply(type, style) ⇒ <code>Boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>RasterOverlayRenderer</code>](#RasterOverlayRenderer)  
**Returns**: <code>Boolean</code> - Can apply ?  

| Param |
| --- |
| type | 
| style | 

<a name="RasterOverlayRenderable"></a>

## RasterOverlayRenderable
Create a renderable for the overlay.
    There is one renderable per overlay and per tile.

**Kind**: global class  

* [RasterOverlayRenderable](#RasterOverlayRenderable)
    * [new RasterOverlayRenderable(bucket)](#new_RasterOverlayRenderable_new)
    * [.onRequestStarted(request)](#RasterOverlayRenderable+onRequestStarted)
    * [.onRequestFinished(completed)](#RasterOverlayRenderable+onRequestFinished)
    * [.initChild(i, j, childTile)](#RasterOverlayRenderable+initChild)
    * [.generateChild(tile)](#RasterOverlayRenderable+generateChild)
    * [.updateChildrenTexture()](#RasterOverlayRenderable+updateChildrenTexture)
    * [.updateTextureFromParent(parent)](#RasterOverlayRenderable+updateTextureFromParent)
    * [.traverse(manager, tile, isLeaf)](#RasterOverlayRenderable+traverse)
    * [.dispose(renderContext, tilePool)](#RasterOverlayRenderable+dispose)

<a name="new_RasterOverlayRenderable_new"></a>

### new RasterOverlayRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="RasterOverlayRenderable+onRequestStarted"></a>

### rasterOverlayRenderable.onRequestStarted(request)
Called when a request is started

**Kind**: instance method of [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)  
**Emits**: [<code>startLoad</code>](#Context+event_startLoad)  

| Param | Type | Description |
| --- | --- | --- |
| request | <code>String</code> | Request |

<a name="RasterOverlayRenderable+onRequestFinished"></a>

### rasterOverlayRenderable.onRequestFinished(completed)
Called when a request is finished

**Kind**: instance method of [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)  
**Emits**: [<code>endLoad</code>](#Context+event_endLoad)  

| Param |
| --- |
| completed | 

<a name="RasterOverlayRenderable+initChild"></a>

### rasterOverlayRenderable.initChild(i, j, childTile)
Initialize a child renderable

**Kind**: instance method of [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)  

| Param |
| --- |
| i | 
| j | 
| childTile | 

<a name="RasterOverlayRenderable+generateChild"></a>

### rasterOverlayRenderable.generateChild(tile)
Generate child renderable

**Kind**: instance method of [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="RasterOverlayRenderable+updateChildrenTexture"></a>

### rasterOverlayRenderable.updateChildrenTexture()
Update the children texture

**Kind**: instance method of [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)  
<a name="RasterOverlayRenderable+updateTextureFromParent"></a>

### rasterOverlayRenderable.updateTextureFromParent(parent)
Update texture from its parent

**Kind**: instance method of [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)  

| Param |
| --- |
| parent | 

<a name="RasterOverlayRenderable+traverse"></a>

### rasterOverlayRenderable.traverse(manager, tile, isLeaf)
Traverse renderable : add it to renderables list if there is a texture
	 Request the texture

**Kind**: instance method of [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| manager |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |
| isLeaf | <code>Boolean</code> |  |

<a name="RasterOverlayRenderable+dispose"></a>

### rasterOverlayRenderable.dispose(renderContext, tilePool)
Dispose the renderable

**Kind**: instance method of [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)  

| Param |
| --- |
| renderContext | 
| tilePool | 

<a name="Bucket"></a>

## Bucket
Bucket constructor for RasterOverlay

**Kind**: global class  

* [Bucket](#Bucket)
    * [new Bucket(layer, style)](#new_Bucket_new)
    * [new Bucket(layer, style)](#new_Bucket_new)
    * [new Bucket(layer)](#new_Bucket_new)
    * [.isCompatible(style)](#Bucket+isCompatible) ⇒ <code>boolean</code>
    * [.createRenderable()](#Bucket+createRenderable) ⇒ [<code>Renderable</code>](#Renderable)
    * [.createRenderable()](#Bucket+createRenderable) ⇒ [<code>Renderable</code>](#Renderable)
    * [.isCompatible(style)](#Bucket+isCompatible) ⇒ <code>Boolean</code>
    * [.createRenderable()](#Bucket+createRenderable) ⇒ [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)

<a name="new_Bucket_new"></a>

### new Bucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="new_Bucket_new"></a>

### new Bucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="new_Bucket_new"></a>

### new Bucket(layer)

| Param |
| --- |
| layer | 

<a name="Bucket+isCompatible"></a>

### bucket.isCompatible(style) ⇒ <code>boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: <code>boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="Bucket+createRenderable"></a>

### bucket.createRenderable() ⇒ [<code>Renderable</code>](#Renderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: [<code>Renderable</code>](#Renderable) - Renderable  
<a name="Bucket+createRenderable"></a>

### bucket.createRenderable() ⇒ [<code>Renderable</code>](#Renderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: [<code>Renderable</code>](#Renderable) - Renderable  
<a name="Bucket+isCompatible"></a>

### bucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="Bucket+createRenderable"></a>

### bucket.createRenderable() ⇒ [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>Bucket</code>](#Bucket)  
**Returns**: [<code>RasterOverlayRenderable</code>](#RasterOverlayRenderable) - Renderable  
<a name="Ray"></a>

## Ray
Ray constructor

**Kind**: global class  

* [Ray](#Ray)
    * [new Ray(origin, dir)](#new_Ray_new)
    * _instance_
        * [.computePoint(t)](#Ray+computePoint) ⇒
        * [.planeIntersect(pt, normal)](#Ray+planeIntersect) ⇒
        * [.sphereIntersect(center, radius)](#Ray+sphereIntersect) ⇒
        * [.triangleIntersectOptimized(verts, i0, i1, i2)](#Ray+triangleIntersectOptimized) ⇒
        * [.nodeIntersect(node, intersects)](#Ray+nodeIntersect) ⇒
        * [.lodNodeIntersect(node, intersects)](#Ray+lodNodeIntersect) ⇒
        * [.geometryIntersect(geometry, intersects)](#Ray+geometryIntersect) ⇒
    * _static_
        * [.createFromPixel(renderContext, x, y)](#Ray.createFromPixel) ⇒ [<code>Ray</code>](#Ray)
        * [.createFromEvent(renderContext, event)](#Ray.createFromEvent) ⇒ [<code>Ray</code>](#Ray)
        * [.Intersection(t)](#Ray.Intersection)

<a name="new_Ray_new"></a>

### new Ray(origin, dir)

| Param |
| --- |
| origin | 
| dir | 

<a name="Ray+computePoint"></a>

### ray.computePoint(t) ⇒
Compute a point on the ray given its t parameter

**Kind**: instance method of [<code>Ray</code>](#Ray)  
**Returns**: Point  

| Param |
| --- |
| t | 

<a name="Ray+planeIntersect"></a>

### ray.planeIntersect(pt, normal) ⇒
Compute intersection between a plan and ray

**Kind**: instance method of [<code>Ray</code>](#Ray)  
**Returns**: The nearest intersection, < 0 if no intersection  

| Param |
| --- |
| pt | 
| normal | 

<a name="Ray+sphereIntersect"></a>

### ray.sphereIntersect(center, radius) ⇒
Compute intersection between a sphere and ray

**Kind**: instance method of [<code>Ray</code>](#Ray)  
**Returns**: the nearest intersection, < 0 if no intersection  

| Param |
| --- |
| center | 
| radius | 

<a name="Ray+triangleIntersectOptimized"></a>

### ray.triangleIntersectOptimized(verts, i0, i1, i2) ⇒
Ray triangle intersection optimized

**Kind**: instance method of [<code>Ray</code>](#Ray)  
**Returns**: the nearest intersection, null if no intersection  

| Param |
| --- |
| verts | 
| i0 | 
| i1 | 
| i2 | 

<a name="Ray+nodeIntersect"></a>

### ray.nodeIntersect(node, intersects) ⇒
**Kind**: instance method of [<code>Ray</code>](#Ray)  
**Returns**: Intersects  

| Param |
| --- |
| node | 
| intersects | 

<a name="Ray+lodNodeIntersect"></a>

### ray.lodNodeIntersect(node, intersects) ⇒
**Kind**: instance method of [<code>Ray</code>](#Ray)  
**Returns**: Intersects  

| Param |
| --- |
| node | 
| intersects | 

<a name="Ray+geometryIntersect"></a>

### ray.geometryIntersect(geometry, intersects) ⇒
**Kind**: instance method of [<code>Ray</code>](#Ray)  
**Returns**: Intersects  

| Param |
| --- |
| geometry | 
| intersects | 

<a name="Ray.createFromPixel"></a>

### Ray.createFromPixel(renderContext, x, y) ⇒ [<code>Ray</code>](#Ray)
Create a ray from a pixel

**Kind**: static method of [<code>Ray</code>](#Ray)  
**Returns**: [<code>Ray</code>](#Ray) - Ray  

| Param |
| --- |
| renderContext | 
| x | 
| y | 

<a name="Ray.createFromEvent"></a>

### Ray.createFromEvent(renderContext, event) ⇒ [<code>Ray</code>](#Ray)
Create a ray from an event

**Kind**: static method of [<code>Ray</code>](#Ray)  
**Returns**: [<code>Ray</code>](#Ray) - Ray  

| Param |
| --- |
| renderContext | 
| event | 

<a name="Ray.Intersection"></a>

### Ray.Intersection(t)
Intersection object returned

**Kind**: static method of [<code>Ray</code>](#Ray)  

| Param |
| --- |
| t | 

<a name="RenderContext"></a>

## RenderContext
RenderContext constructor

**Kind**: global class  

* [RenderContext](#RenderContext)
    * [new RenderContext(options)](#new_RenderContext_new)
    * [.requestFrame()](#RenderContext+requestFrame)
    * [.deactivate()](#RenderContext+deactivate)
    * [.activate()](#RenderContext+activate)
    * [.frame()](#RenderContext+frame)
    * [.updateViewDependentProperties()](#RenderContext+updateViewDependentProperties)
    * [.getXYRelativeToCanvas(event)](#RenderContext+getXYRelativeToCanvas) ⇒
    * [.computePixelSizeVector(mv)](#RenderContext+computePixelSizeVector) ⇒
    * [.getPixelFrom3D(x, y, z)](#RenderContext+getPixelFrom3D) ⇒ <code>Array</code>
    * [.createNonPowerOfTwoTextureFromImage(image, invertY)](#RenderContext+createNonPowerOfTwoTextureFromImage) ⇒

<a name="new_RenderContext_new"></a>

### new RenderContext(options)

| Param | Description |
| --- | --- |
| options | Configuration properties for the Planet :          <ul>          <li>shadersPath : Shaders directory path ( "../shaders/" as default)</li>          <li>tileErrorTreshold : Tile error treshold (4 as default)</li>          <li>lighting : Lighting ? (false as default))</li>          <li>continuousRendering : Have to continuously render ? (false as default)</li>          </ul> |

<a name="RenderContext+requestFrame"></a>

### renderContext.requestFrame()
Request a frame

**Kind**: instance method of [<code>RenderContext</code>](#RenderContext)  
<a name="RenderContext+deactivate"></a>

### renderContext.deactivate()
Deactivate render context

**Kind**: instance method of [<code>RenderContext</code>](#RenderContext)  
<a name="RenderContext+activate"></a>

### renderContext.activate()
Activate render context

**Kind**: instance method of [<code>RenderContext</code>](#RenderContext)  
<a name="RenderContext+frame"></a>

### renderContext.frame()
Frame of the application

**Kind**: instance method of [<code>RenderContext</code>](#RenderContext)  
<a name="RenderContext+updateViewDependentProperties"></a>

### renderContext.updateViewDependentProperties()
Update properies that depends on the view matrix

**Kind**: instance method of [<code>RenderContext</code>](#RenderContext)  
<a name="RenderContext+getXYRelativeToCanvas"></a>

### renderContext.getXYRelativeToCanvas(event) ⇒
Get mouse coordinates relative to the canvas element

**Kind**: instance method of [<code>RenderContext</code>](#RenderContext)  
**Returns**: Coordinates  

| Param |
| --- |
| event | 

<a name="RenderContext+computePixelSizeVector"></a>

### renderContext.computePixelSizeVector(mv) ⇒
Compute the pixel size vector

**Kind**: instance method of [<code>RenderContext</code>](#RenderContext)  
**Returns**: pixelSizeVector  

| Param |
| --- |
| mv | 

<a name="RenderContext+getPixelFrom3D"></a>

### renderContext.getPixelFrom3D(x, y, z) ⇒ <code>Array</code>
Get pixel from 3D
TODO: move it to Planet/Sky too ?

**Kind**: instance method of [<code>RenderContext</code>](#RenderContext)  
**Returns**: <code>Array</code> - Point as array of 2 float  

| Param |
| --- |
| x | 
| y | 
| z | 

<a name="RenderContext+createNonPowerOfTwoTextureFromImage"></a>

### renderContext.createNonPowerOfTwoTextureFromImage(image, invertY) ⇒
Create a non power of two texture from an image

**Kind**: instance method of [<code>RenderContext</code>](#RenderContext)  
**Returns**: Texture  

| Param |
| --- |
| image | 
| invertY | 

<a name="RendererTileData"></a>

## RendererTileData
RendererTileData constructor
    Contains a list of renderables for the tiles

**Kind**: global class  

* [RendererTileData](#RendererTileData)
    * [new RendererTileData(manager)](#new_RendererTileData_new)
    * [.initChild(childTile, i, j)](#RendererTileData+initChild)
    * [.traverse(tile, isLeaf)](#RendererTileData+traverse)
    * [.getRenderable(bucket)](#RendererTileData+getRenderable) ⇒
    * [.dispose(renderContext, tilePool)](#RendererTileData+dispose)

<a name="new_RendererTileData_new"></a>

### new RendererTileData(manager)

| Param |
| --- |
| manager | 

<a name="RendererTileData+initChild"></a>

### rendererTileData.initChild(childTile, i, j)
Initialize a child tile

**Kind**: instance method of [<code>RendererTileData</code>](#RendererTileData)  

| Param |
| --- |
| childTile | 
| i | 
| j | 

<a name="RendererTileData+traverse"></a>

### rendererTileData.traverse(tile, isLeaf)
Traverse the renderer data

**Kind**: instance method of [<code>RendererTileData</code>](#RendererTileData)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |
| isLeaf |  |  |

<a name="RendererTileData+getRenderable"></a>

### rendererTileData.getRenderable(bucket) ⇒
Get a renderable from the tile, given the bucket

**Kind**: instance method of [<code>RendererTileData</code>](#RendererTileData)  
**Returns**: Renderable  

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="RendererTileData+dispose"></a>

### rendererTileData.dispose(renderContext, tilePool)
Dispose renderable data from tile

**Kind**: instance method of [<code>RendererTileData</code>](#RendererTileData)  

| Param |
| --- |
| renderContext | 
| tilePool | 

<a name="StencilPolygonRenderer"></a>

## StencilPolygonRenderer
Basic renderer for polygon

**Kind**: global class  

* [StencilPolygonRenderer](#StencilPolygonRenderer)
    * [new StencilPolygonRenderer(globe)](#new_StencilPolygonRenderer_new)
    * [.render(renderables, start, end)](#StencilPolygonRenderer+render)
    * [.canApply(type, style)](#StencilPolygonRenderer+canApply) ⇒ <code>Boolean</code>
    * [.createBucket(layer, style)](#StencilPolygonRenderer+createBucket) ⇒ [<code>PolygonBucket</code>](#PolygonBucket)

<a name="new_StencilPolygonRenderer_new"></a>

### new StencilPolygonRenderer(globe)

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | AbstractGlobe |

<a name="StencilPolygonRenderer+render"></a>

### stencilPolygonRenderer.render(renderables, start, end)
Render all the polygons

**Kind**: instance method of [<code>StencilPolygonRenderer</code>](#StencilPolygonRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| renderables |  |  |
| start | <code>Integer</code> | Start index |
| end | <code>Integer</code> | End index |

<a name="StencilPolygonRenderer+canApply"></a>

### stencilPolygonRenderer.canApply(type, style) ⇒ <code>Boolean</code>
Check if renderer is applicable

**Kind**: instance method of [<code>StencilPolygonRenderer</code>](#StencilPolygonRenderer)  
**Returns**: <code>Boolean</code> - Can apply ?  

| Param |
| --- |
| type | 
| style | 

<a name="StencilPolygonRenderer+createBucket"></a>

### stencilPolygonRenderer.createBucket(layer, style) ⇒ [<code>PolygonBucket</code>](#PolygonBucket)
Create a bucket

**Kind**: instance method of [<code>StencilPolygonRenderer</code>](#StencilPolygonRenderer)  
**Returns**: [<code>PolygonBucket</code>](#PolygonBucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="PolygonRenderable"></a>

## PolygonRenderable
Renderable constructor for Polygon

**Kind**: global class  

* [PolygonRenderable](#PolygonRenderable)
    * [new PolygonRenderable(bucket)](#new_PolygonRenderable_new)
    * [new PolygonRenderable(bucket)](#new_PolygonRenderable_new)
    * [new PolygonRenderable(bucket)](#new_PolygonRenderable_new)
    * [.buildVerticesAndIndices(tile, coordinates)](#PolygonRenderable+buildVerticesAndIndices)
    * [.build(geometry)](#PolygonRenderable+build)
    * [.add(geometry)](#PolygonRenderable+add)
    * [.remove(geometry)](#PolygonRenderable+remove)
    * [.dispose(renderContext)](#PolygonRenderable+dispose)
    * [.bindBuffers(renderContext)](#BatchRenderable+bindBuffers)

<a name="new_PolygonRenderable_new"></a>

### new PolygonRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="new_PolygonRenderable_new"></a>

### new PolygonRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="new_PolygonRenderable_new"></a>

### new PolygonRenderable(bucket)

| Param | Type | Description |
| --- | --- | --- |
| bucket | [<code>Bucket</code>](#Bucket) | Bucket |

<a name="PolygonRenderable+buildVerticesAndIndices"></a>

### polygonRenderable.buildVerticesAndIndices(tile, coordinates)
Clamp a polygon on a tile

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |
| coordinates | <code>Array</code> |  |

<a name="PolygonRenderable+build"></a>

### polygonRenderable.build(geometry)
Add a geometry to the renderbale
Vertex buffer : geometry|extrude
Index buffer : geometry triangles|extrude triangles|lines
Normal buffer : normals.xyz, extrude value as w

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  

| Param |
| --- |
| geometry | 

<a name="PolygonRenderable+add"></a>

### polygonRenderable.add(geometry)
Add polygon to renderer

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  
**Overrides**: [<code>add</code>](#BatchRenderable+add)  

| Param |
| --- |
| geometry | 

<a name="PolygonRenderable+remove"></a>

### polygonRenderable.remove(geometry)
Remove a geometry from the renderable

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  
**Overrides**: [<code>remove</code>](#BatchRenderable+remove)  

| Param |
| --- |
| geometry | 

<a name="PolygonRenderable+dispose"></a>

### polygonRenderable.dispose(renderContext)
Dispose the renderable

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  
**Overrides**: [<code>dispose</code>](#BatchRenderable+dispose)  

| Param |
| --- |
| renderContext | 

<a name="BatchRenderable+bindBuffers"></a>

### polygonRenderable.bindBuffers(renderContext)
Must be call before rendering

**Kind**: instance method of [<code>PolygonRenderable</code>](#PolygonRenderable)  

| Param | Type | Description |
| --- | --- | --- |
| renderContext | <code>renderContext</code> | Render context |

<a name="PolygonBucket"></a>

## PolygonBucket
Bucket constructor for PolygonRenderer

**Kind**: global class  

* [PolygonBucket](#PolygonBucket)
    * [new PolygonBucket(layer, style)](#new_PolygonBucket_new)
    * [new PolygonBucket(layer, style)](#new_PolygonBucket_new)
    * [new PolygonBucket(layer, style)](#new_PolygonBucket_new)
    * [.createRenderable()](#PolygonBucket+createRenderable) ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
    * [.isCompatible(style)](#PolygonBucket+isCompatible) ⇒ <code>Boolean</code>
    * [.createRenderable()](#PolygonBucket+createRenderable) ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
    * [.isCompatible(style)](#PolygonBucket+isCompatible) ⇒ <code>Boolean</code>
    * [.createRenderable()](#PolygonBucket+createRenderable) ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
    * [.isCompatible(style)](#PolygonBucket+isCompatible) ⇒ <code>Boolean</code>

<a name="new_PolygonBucket_new"></a>

### new PolygonBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="new_PolygonBucket_new"></a>

### new PolygonBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="new_PolygonBucket_new"></a>

### new PolygonBucket(layer, style)

| Param |
| --- |
| layer | 
| style | 

<a name="PolygonBucket+createRenderable"></a>

### polygonBucket.createRenderable() ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: [<code>PolygonRenderable</code>](#PolygonRenderable) - Renderable  
<a name="PolygonBucket+isCompatible"></a>

### polygonBucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="PolygonBucket+createRenderable"></a>

### polygonBucket.createRenderable() ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: [<code>PolygonRenderable</code>](#PolygonRenderable) - Renderable  
<a name="PolygonBucket+isCompatible"></a>

### polygonBucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="PolygonBucket+createRenderable"></a>

### polygonBucket.createRenderable() ⇒ [<code>PolygonRenderable</code>](#PolygonRenderable)
Create a renderable for this bucket

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: [<code>PolygonRenderable</code>](#PolygonRenderable) - Renderable  
<a name="PolygonBucket+isCompatible"></a>

### polygonBucket.isCompatible(style) ⇒ <code>Boolean</code>
Check if a bucket is compatible

**Kind**: instance method of [<code>PolygonBucket</code>](#PolygonBucket)  
**Returns**: <code>Boolean</code> - Is compatible ?  

| Param |
| --- |
| style | 

<a name="VectorRenderer"></a>

## VectorRenderer
VectorRenderer constructor

**Kind**: global class  

* [VectorRenderer](#VectorRenderer)
    * [new VectorRenderer(globe)](#new_VectorRenderer_new)
    * [.findBucket(layer, style)](#VectorRenderer+findBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.generateLevelZero(tile)](#VectorRenderer+generateLevelZero)
    * [.addGeometry(layer, geometry, style)](#VectorRenderer+addGeometry)
    * [.removeGeometry(geometry)](#VectorRenderer+removeGeometry)
    * [.getOrCreateBucket(layer, geometry, style)](#VectorRenderer+getOrCreateBucket) ⇒ [<code>Bucket</code>](#Bucket)
    * [.addGeometryToTile(layer, geometry, style, tile)](#VectorRenderer+addGeometryToTile)
    * [.removeGeometryFromTile(geometry, tile)](#VectorRenderer+removeGeometryFromTile)

<a name="new_VectorRenderer_new"></a>

### new VectorRenderer(globe)

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | AbstractGlobe |

<a name="VectorRenderer+findBucket"></a>

### vectorRenderer.findBucket(layer, style) ⇒ [<code>Bucket</code>](#Bucket)
Find a compatible bucket

**Kind**: instance method of [<code>VectorRenderer</code>](#VectorRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| style | 

<a name="VectorRenderer+generateLevelZero"></a>

### vectorRenderer.generateLevelZero(tile)
Generate the level zero for a tile

**Kind**: instance method of [<code>VectorRenderer</code>](#VectorRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRenderer+addGeometry"></a>

### vectorRenderer.addGeometry(layer, geometry, style)
Add a geometry to a vector renderer

**Kind**: instance method of [<code>VectorRenderer</code>](#VectorRenderer)  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRenderer+removeGeometry"></a>

### vectorRenderer.removeGeometry(geometry)
Remove a geometry from a vector renderer

**Kind**: instance method of [<code>VectorRenderer</code>](#VectorRenderer)  

| Param |
| --- |
| geometry | 

<a name="VectorRenderer+getOrCreateBucket"></a>

### vectorRenderer.getOrCreateBucket(layer, geometry, style) ⇒ [<code>Bucket</code>](#Bucket)
Get or create a bucket for the given configuration

**Kind**: instance method of [<code>VectorRenderer</code>](#VectorRenderer)  
**Returns**: [<code>Bucket</code>](#Bucket) - Bucket  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRenderer+addGeometryToTile"></a>

### vectorRenderer.addGeometryToTile(layer, geometry, style, tile)
Add a geometry to a tile

**Kind**: instance method of [<code>VectorRenderer</code>](#VectorRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| layer |  |  |
| geometry |  |  |
| style |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRenderer+removeGeometryFromTile"></a>

### vectorRenderer.removeGeometryFromTile(geometry, tile)
Remove a geometry from a tile

**Kind**: instance method of [<code>VectorRenderer</code>](#VectorRenderer)  

| Param | Type | Description |
| --- | --- | --- |
| geometry |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRendererManager"></a>

## VectorRendererManager
VectorRendererManager constructor

**Kind**: global class  

* [VectorRendererManager](#VectorRendererManager)
    * [new VectorRendererManager(globe)](#new_VectorRendererManager_new)
    * [.getRenderer(geometry, style)](#VectorRendererManager+getRenderer) ⇒
    * [.generate(tile)](#VectorRendererManager+generate)
    * [.addGeometry(layer, geometry, style)](#VectorRendererManager+addGeometry)
    * [.removeGeometry(geometry, layer)](#VectorRendererManager+removeGeometry) ⇒ <code>Boolean</code>
    * [.addGeometryToTile(layer, geometry, style, tile)](#VectorRendererManager+addGeometryToTile)
    * [.removeGeometryFromTile(geometry, tile)](#VectorRendererManager+removeGeometryFromTile)
    * [.render()](#VectorRendererManager+render)

<a name="new_VectorRendererManager_new"></a>

### new VectorRendererManager(globe)

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>AbstractGlobe</code>](#AbstractGlobe) | AbstractGlobe |

<a name="VectorRendererManager+getRenderer"></a>

### vectorRendererManager.getRenderer(geometry, style) ⇒
Get a renderer

**Kind**: instance method of [<code>VectorRendererManager</code>](#VectorRendererManager)  
**Returns**: Renderer  

| Param |
| --- |
| geometry | 
| style | 

<a name="VectorRendererManager+generate"></a>

### vectorRendererManager.generate(tile)
Generate the tile data

**Kind**: instance method of [<code>VectorRendererManager</code>](#VectorRendererManager)  

| Param | Type | Description |
| --- | --- | --- |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRendererManager+addGeometry"></a>

### vectorRendererManager.addGeometry(layer, geometry, style)
Add a geometry to the renderer

**Kind**: instance method of [<code>VectorRendererManager</code>](#VectorRendererManager)  

| Param |
| --- |
| layer | 
| geometry | 
| style | 

<a name="VectorRendererManager+removeGeometry"></a>

### vectorRendererManager.removeGeometry(geometry, layer) ⇒ <code>Boolean</code>
Remove a geometry from the renderer

**Kind**: instance method of [<code>VectorRendererManager</code>](#VectorRendererManager)  

| Param |
| --- |
| geometry | 
| layer | 

<a name="VectorRendererManager+addGeometryToTile"></a>

### vectorRendererManager.addGeometryToTile(layer, geometry, style, tile)
Add a geometry to a tile

**Kind**: instance method of [<code>VectorRendererManager</code>](#VectorRendererManager)  

| Param | Type | Description |
| --- | --- | --- |
| layer |  |  |
| geometry |  |  |
| style |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRendererManager+removeGeometryFromTile"></a>

### vectorRendererManager.removeGeometryFromTile(geometry, tile)
Remove a geometry from a tile

**Kind**: instance method of [<code>VectorRendererManager</code>](#VectorRendererManager)  

| Param | Type | Description |
| --- | --- | --- |
| geometry |  |  |
| tile | [<code>Tile</code>](#Tile) | Tile |

<a name="VectorRendererManager+render"></a>

### vectorRendererManager.render()
Render all

**Kind**: instance method of [<code>VectorRendererManager</code>](#VectorRendererManager)  
<a name="MatrixArray"></a>

## MatrixArray
System-specific optimal array type

**Kind**: global class  
<a name="vec3"></a>

## vec3
3 Dimensional Vector

**Kind**: global class  
<a name="mat3"></a>

## mat3
3x3 Matrix

**Kind**: global class  
<a name="mat4"></a>

## mat4
4x4 Matrix

**Kind**: global class  
<a name="quat4"></a>

## quat4
**Kind**: global class  
<a name="AbstractNameResolverer"></a>

## AbstractNameResolverer
Abstract Wrapper constructor

**Kind**: global class  
**Implements**: [<code>NameResolver</code>](#NameResolver)  
<a name="new_AbstractNameResolverer_new"></a>

### new AbstractNameResolverer(options)

| Param | Type | Description |
| --- | --- | --- |
| options | [<code>Context</code>](#Context) | Context |

<a name="init"></a>

## init
**Kind**: global class  
<a name="new_init_new"></a>

### new init(options)

| Param | Description |
| --- | --- |
| options | Configuration options        <ul>            <li>planet: planet</li>            <li>layers: Layers</li>        </ul> |

<a name="Tile constructor"></a>

## Tile constructor
**Kind**: global class  
<a name="GeoTiling constructor"></a>

## GeoTiling constructor
**Kind**: global class  
<a name="HEALPixTiling"></a>

## HEALPixTiling
**Kind**: global class  
<a name="new_HEALPixTiling_new"></a>

### new HEALPixTiling(order, options)
HEALPixTiling constructor


| Param | Description |
| --- | --- |
| order | Starting tiling order |
| options | Options        <ul>            <li>coordSystem: Coordinate system of the given tiling</li>        </ul> |

<a name="Tile constructor"></a>

## Tile constructor
**Kind**: global class  
<a name="Mesh constructor"></a>

## Mesh constructor
**Kind**: global class  
<a name="Tile"></a>

## Tile
**Kind**: global class  
<a name="new_Tile_new"></a>

### new Tile()
Tile constructor

<a name="TileIndexBuffer
     TileIndexBuffer"></a>

## TileIndexBuffer
     TileIndexBuffer
**Kind**: global class  
<a name="TileManager constructor

         Take in parameters its parent _ can be a globe or a sky"></a>

## TileManager constructor

         Take in parameters its parent : can be a globe or a sky
**Kind**: global class  
<a name="TilePool constructor"></a>

## TilePool constructor
**Kind**: global class  
<a name="TileRequest constructor"></a>

## TileRequest constructor
**Kind**: global class  
<a name="TiledVectorRenderable constructor"></a>

## TiledVectorRenderable constructor
**Kind**: global class  
<a name="TiledVectorRenderer constructor"></a>

## TiledVectorRenderer constructor
**Kind**: global class  
<a name="AttributionHandler"></a>

## AttributionHandler
Manage the attributions

**Kind**: global class  

* [AttributionHandler](#AttributionHandler)
    * [new AttributionHandler(globe, options)](#new_AttributionHandler_new)
    * [.removeAttribution(layer)](#AttributionHandler+removeAttribution)
    * [.addAttribution(layer)](#AttributionHandler+addAttribution)
    * [.toggleAttribution(layer)](#AttributionHandler+toggleAttribution)

<a name="new_AttributionHandler_new"></a>

### new AttributionHandler(globe, options)

| Param | Type | Description |
| --- | --- | --- |
| globe | [<code>Globe</code>](#Globe) | Globe |
| options |  | Configuration properties     <ul>     <li>element : the HTML element to show attributions, can be a string (the ID) or the DOM element itself</li>     </ul> |

<a name="AttributionHandler+removeAttribution"></a>

### attributionHandler.removeAttribution(layer)
Remove attribution from HTML

**Kind**: instance method of [<code>AttributionHandler</code>](#AttributionHandler)  

| Param | Type | Description |
| --- | --- | --- |
| layer | [<code>Layer</code>](#Layer) | Layer |

<a name="AttributionHandler+addAttribution"></a>

### attributionHandler.addAttribution(layer)
Add attribution in HTML

**Kind**: instance method of [<code>AttributionHandler</code>](#AttributionHandler)  

| Param | Type | Description |
| --- | --- | --- |
| layer | [<code>Layer</code>](#Layer) | Layer |

<a name="AttributionHandler+toggleAttribution"></a>

### attributionHandler.toggleAttribution(layer)
Toggle attribution

**Kind**: instance method of [<code>AttributionHandler</code>](#AttributionHandler)  

| Param | Type | Description |
| --- | --- | --- |
| layer | [<code>Layer</code>](#Layer) | Layer |

<a name="Event"></a>

## Event
A light-weight event object.

**Kind**: global class  
<a name="ImageRequest constructor"></a>

## ImageRequest constructor
**Kind**: global class  
<a name="Long"></a>

## Long
Long class for only unsigned integers
 Constructs a 64-bit two's-complement integer, given its low and high 32-bit
 values as *signed* integers.  See the from* functions below for more
 convenient ways of constructing Longs.

 The internal representation of a long is the two given signed, 32-bit values.
 We use 32-bit pieces because these are the size of integers on which
 Javascript performs bit-operations.  For operations like addition and
 multiplication, we split each number into 16-bit pieces, which can easily be
 multiplied within Javascript's floating-point representation without overflow
 or change in sign.

 In the algorithms below, we frequently reduce the negative case to the
 positive case by negating the input(s) and then post-processing the result.
 Note that we must ALWAYS check specially whether those values are MIN_VALUE
 (-2^63) because -MIN_VALUE == MIN_VALUE (since 2^63 cannot be represented as
 a positive number, it overflows back into a negative).  Not handling this
case would often result in infinite recursion.

**Kind**: global class  

* [Long](#Long)
    * [new Long(low, high)](#new_Long_new)
    * _instance_
        * [.compare()](#Long+compare) ⇒ <code>number</code>
        * [.negate()](#Long+negate) ⇒ [<code>Long</code>](#Long)
        * [.add(other)](#Long+add) ⇒ [<code>Long</code>](#Long)
        * [.subtract(other)](#Long+subtract) ⇒ [<code>Long</code>](#Long)
        * [.multiply(other)](#Long+multiply) ⇒ [<code>Long</code>](#Long)
        * [.and(other)](#Long+and) ⇒ [<code>Long</code>](#Long)
        * [.or(other)](#Long+or) ⇒ [<code>Long</code>](#Long)
        * [.shiftRightUnsigned(numBits)](#Long+shiftRightUnsigned) ⇒ [<code>Long</code>](#Long)
    * _static_
        * [.fromInt(value)](#Long.fromInt) ⇒ [<code>Long</code>](#Long)
        * [.fromNumber(value)](#Long.fromNumber) ⇒ [<code>Long</code>](#Long)
        * [.fromBits(lowBits, highBits)](#Long.fromBits) ⇒ [<code>Long</code>](#Long)

<a name="new_Long_new"></a>

### new Long(low, high)

| Param | Type | Description |
| --- | --- | --- |
| low | <code>number</code> | The low (signed) 32 bits of the long. |
| high | <code>number</code> | The high (signed) 32 bits of the long. |

<a name="Long+compare"></a>

### long.compare() ⇒ <code>number</code>
Compares this Long with the given one.

**Kind**: instance method of [<code>Long</code>](#Long)  
**Returns**: <code>number</code> - 0 if they are the same, 1 if the this is greater, and -1
    if the given one is greater.  
<a name="Long+negate"></a>

### long.negate() ⇒ [<code>Long</code>](#Long)
Return the negation

**Kind**: instance method of [<code>Long</code>](#Long)  
**Returns**: [<code>Long</code>](#Long) - The negation of this value.  
<a name="Long+add"></a>

### long.add(other) ⇒ [<code>Long</code>](#Long)
Returns the sum of this and the given Long.

**Kind**: instance method of [<code>Long</code>](#Long)  
**Returns**: [<code>Long</code>](#Long) - The sum of this and the given Long.  

| Param | Type | Description |
| --- | --- | --- |
| other | [<code>Long</code>](#Long) | Long to add to this one. |

<a name="Long+subtract"></a>

### long.subtract(other) ⇒ [<code>Long</code>](#Long)
Returns the difference of this and the given Long.

**Kind**: instance method of [<code>Long</code>](#Long)  
**Returns**: [<code>Long</code>](#Long) - The difference of this and the given Long.  

| Param | Type | Description |
| --- | --- | --- |
| other | [<code>Long</code>](#Long) | Long to subtract from this. |

<a name="Long+multiply"></a>

### long.multiply(other) ⇒ [<code>Long</code>](#Long)
Returns the product of this and the given long.

**Kind**: instance method of [<code>Long</code>](#Long)  
**Returns**: [<code>Long</code>](#Long) - The product of this and the other.  

| Param | Type | Description |
| --- | --- | --- |
| other | [<code>Long</code>](#Long) | Long to multiply with this. |

<a name="Long+and"></a>

### long.and(other) ⇒ [<code>Long</code>](#Long)
Returns the bitwise-AND of this Long and the given one.

**Kind**: instance method of [<code>Long</code>](#Long)  
**Returns**: [<code>Long</code>](#Long) - The bitwise-AND of this and the other.  

| Param | Type | Description |
| --- | --- | --- |
| other | [<code>Long</code>](#Long) | The Long with which to AND. |

<a name="Long+or"></a>

### long.or(other) ⇒ [<code>Long</code>](#Long)
Returns the bitwise-OR of this Long and the given one.

**Kind**: instance method of [<code>Long</code>](#Long)  
**Returns**: [<code>Long</code>](#Long) - The bitwise-OR of this and the other.  

| Param | Type | Description |
| --- | --- | --- |
| other | [<code>Long</code>](#Long) | The Long with which to OR. |

<a name="Long+shiftRightUnsigned"></a>

### long.shiftRightUnsigned(numBits) ⇒ [<code>Long</code>](#Long)
Returns this Long with bits shifted to the right by the given amount, with
the new top bits matching the current sign bit.

**Kind**: instance method of [<code>Long</code>](#Long)  
**Returns**: [<code>Long</code>](#Long) - This shifted to the right by the given amount, with
    zeros placed into the new leading bits.  

| Param | Type | Description |
| --- | --- | --- |
| numBits | <code>number</code> | The number of bits by which to shift. |

<a name="Long.fromInt"></a>

### Long.fromInt(value) ⇒ [<code>Long</code>](#Long)
Returns a Long representing the given (32-bit) integer value.

**Kind**: static method of [<code>Long</code>](#Long)  
**Returns**: [<code>Long</code>](#Long) - The corresponding Long value.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | The 32-bit integer in question. |

<a name="Long.fromNumber"></a>

### Long.fromNumber(value) ⇒ [<code>Long</code>](#Long)
Returns a Long representing the given value, provided that it is a finite
number.  Otherwise, zero is returned.

**Kind**: static method of [<code>Long</code>](#Long)  
**Returns**: [<code>Long</code>](#Long) - The corresponding Long value.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | The number in question. |

<a name="Long.fromBits"></a>

### Long.fromBits(lowBits, highBits) ⇒ [<code>Long</code>](#Long)
Returns a Long representing the 64-bit integer that comes by concatenating
the given high and low bits.  Each is assumed to use 32 bits.

**Kind**: static method of [<code>Long</code>](#Long)  
**Returns**: [<code>Long</code>](#Long) - The corresponding Long value.  

| Param | Type | Description |
| --- | --- | --- |
| lowBits | <code>number</code> | The low 32-bits. |
| highBits | <code>number</code> | The high 32-bits. |

<a name="Stats"></a>

## Stats
Display some rendering statistics in a HTML element

**Kind**: global class  
<a name="new_Stats_new"></a>

### new Stats(Context, options, {boolean)

| Param | Type | Description |
| --- | --- | --- |
| Context | [<code>Context</code>](#Context) |  |
| options | <code>Object</code> | Configuration properties for Stats. |
| [options.element] | <code>Object</code> | the HTML element to receivce statistcs, can be a string (the ID) or the DOM element itself |
| {boolean |  | {[options.verbose=false] - the verbosity of the stats, default is false |

<a name="GENERAL_WAVELENGTH"></a>

## GENERAL_WAVELENGTH : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Radio | <code>String</code> | Radio |
| Millimeter | <code>String</code> | Millimeter |
| Infrared | <code>String</code> | Infrared |
| Optical | <code>String</code> | Optical |
| UV | <code>String</code> | UV |
| EUV | <code>String</code> | EUV |
| X-ray | <code>String</code> | X-ray |
| Gamma-ray | <code>String</code> | Gamma-ray |

<a name="HIPS_FRAME"></a>

## HIPS_FRAME : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| equatorial | <code>String</code> | equatorial |
| galactic | <code>String</code> | galactic |
| ecliptic | <code>String</code> | ecliptic |

<a name="HIPS_TILE_FORMAT"></a>

## HIPS_TILE_FORMAT : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| jpeg | <code>String</code> | jpeg |
| png | <code>String</code> | png |
| fits | <code>String</code> | fits |
| tsv | <code>String</code> | tsv |

<a name="SAMPLING"></a>

## SAMPLING : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| none | <code>String</code> | none |
| nearest | <code>String</code> | nearest |
| bilinear | <code>String</code> | bilinear |

<a name="PIXEL_OVERLAY"></a>

## PIXEL_OVERLAY : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| add | <code>String</code> | add |
| mean | <code>String</code> | mean |
| first | <code>String</code> | first |
| border_fading | <code>String</code> | border_fading |
| custom | <code>String</code> | custom |

<a name="SKY_VAL"></a>

## SKY_VAL : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| none | <code>String</code> | none |
| hips_estimation | <code>String</code> | hips_estimation |
| fits_keyword | <code>String</code> | fits_keyword |

<a name="DATA_PRODUCT_TYPE"></a>

## DATA_PRODUCT_TYPE : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| image | <code>String</code> | image |
| cube | <code>String</code> | cube |
| catalog | <code>String</code> | catalog |
| meta | <code>String</code> | meta |

<a name="SUB_TYPE_DATA"></a>

## SUB_TYPE_DATA : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| color | <code>String</code> | color |
| live | <code>String</code> | live |

<a name="HIPS_METADATA"></a>

## HIPS_METADATA : <code>object</code>
Hips data model
Mandatory, description, isMultiple, default value, distinctvalue, isArray

**Kind**: global namespace  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| creator_did | <code>String</code> |  | Unique ID of the HiPS - Format: IVOID - Ex : ivo://CDS/P/2MASS/J |
| publisher_id | <code>String</code> |  | Unique ID of the HiPS publisher – Format: IVOID - Ex : ivo://CDS |
| obs_collection | <code>String</code> |  | Short name of original data set – Format: one word – Ex : 2MASS |
| obs_title | <code>String</code> |  | Data set title – Format: free text, one line – Ex : HST F110W observations |
| obs_description | <code>String</code> |  | Data set description – Format: free text, longer free text description of the dataset |
| obs_ack | <code>String</code> |  | Acknowledgment mention" |
| prov_progenitor | <code>String</code> |  | Provenance of the original data – Format: free text |
| bib_reference | <code>String</code> |  | Bibliographic reference |
| bib_reference_url | <code>String</code> |  | URL to bibliographic reference |
| obs_copyright | <code>String</code> |  | Copyright mention – Format: free text |
| obs_copyright_url | <code>String</code> |  | URL to a copyright mention |
| obs_regime | [<code>GENERAL_WAVELENGTH</code>](#GENERAL_WAVELENGTH) |  | General wavelength |
| data_ucd | <code>String</code> |  | UCD describing data contents |
| hips_version | <code>String</code> | <code>&quot;1.4&quot;</code> | Number of HiPS version – Format: number |
| hips_builder | <code>String</code> |  | Name and version of the tool used for building the HiPS – Format: free text |
| hips_publisher | <code>String</code> |  | Institute or person who built the HiPS – Format: free text – Ex : CDS (T.Boch) |
| hips_creation_date | <code>String</code> |  | HiPS first creation date - Format: ISO 8601 => YYYY-mm-ddTHH:MMZ |
| hips_release_date | <code>String</code> |  | Last HiPS update date - Format: ISO 8601 => YYYY-mm-ddTHH:MMZ |
| hips_service_url | <code>String</code> |  | HiPS access url – Format: URL |
| hips_status | <code>String</code> |  | HiPS status |
| hips_estsize | <code>String</code> |  | HiPS size estimation – Format: positive integer – Unit : KB |
| hips_frame | [<code>HIPS_FRAME</code>](#HIPS_FRAME) |  | Coordinate frame reference |
| hips_order | <code>int</code> |  | Deepest HiPS order – Format: positive integer |
| hips_tile_width | <code>int</code> | <code>512</code> | Tiles width in pixels – Format: positive integer |
| hips_tile_format | [<code>HIPS_TILE_FORMAT</code>](#HIPS_TILE_FORMAT) |  | List of available tile formats |
| hips_pixel_cut | <code>String</code> |  | Suggested pixel display cut range (physical values) – Format: min max |
| hips_data_range | <code>String</code> |  | Pixel data range taken into account during the HiPS generation (physical values) – Format: min max – Ex : -18.5 510.5 |
| hips_sampling | [<code>SAMPLING</code>](#SAMPLING) |  | Sampling applied for the HiPS generation |
| hips_overlay | [<code>PIXEL_OVERLAY</code>](#PIXEL_OVERLAY) |  | Pixel composition method applied on the image overlay region during HiPS generation |
| hips_skyval | [<code>SKY_VAL</code>](#SKY_VAL) |  | Sky background subtraction method applied during HiPS generation |
| hips_pixel_bitpix | <code>String</code> |  | Fits tile BITPIX code |
| data_pixel_bitpix | <code>String</code> |  | Original data BITPIX code |
| dataproduct_type | [<code>DATA_PRODUCT_TYPE</code>](#DATA_PRODUCT_TYPE) |  | Type of data |
| dataproduct_subtype | [<code>SUB_TYPE_DATA</code>](#SUB_TYPE_DATA) |  | Subtype of data |
| hips_progenitor_url | <code>String</code> |  | URL to an associated progenitor HiPS |
| hips_cat_nrows | <code>int</code> |  | Number of rows of the HiPS catalog |
| hips_cube_depth | <code>int</code> |  | Number of frames of the HiPS cube |
| hips_cube_firstframe | <code>int</code> | <code>0</code> | Initial first index frame to display for a HiPS cube |
| data_cube_crpix3 | <code>float</code> |  | Coef for computing physical channel value |
| data_cube_crval3 | <code>float</code> |  | Coef for computing physical channel value |
| data_cube_cdelt3 | <code>float</code> |  | Coef for computing physical channel value |
| data_cube_bunit3 | <code>String</code> |  | Third axis unit |
| hips_initial_ra | <code>float</code> |  | Default RA display position (ICRS frame) – Unit : degrees |
| hips_initial_dec | <code>float</code> |  | Default DEC display position (ICRS frame) – Unit : degrees |
| hips_initial_fov | <code>float</code> |  | Default display size – Unit : degrees |
| hips_pixel_scale | <code>float</code> |  | HiPS pixel angular resolution at the highest order – Unit : degrees |
| s_pixel_scale | <code>float</code> |  | Best pixel angular resolution of the original images – Unit : degrees |
| t_min | <code>float</code> |  | Start time of the observations - Representation: MJD |
| t_max | <code>float</code> |  | Stop time of the observations - Representation: MJD |
| em_min | <code>float</code> |  | Start in spectral coordinates – Unit: meters |
| em_max | <code>float</code> |  | Stop in spectral coordinates – Unit: meters |
| client_category | <code>String</code> |  | / separated keywords suggesting a display hierarchy to the client – Ex : Image/InfraRed |
| client_sort_key | <code>String</code> |  | Sort key suggesting a display order to the client inside a client_category – Sort : alphanumeric |
| addendum_did | <code>String</code> |  | In case of “live” HiPS, creator_did of the added HiPS |
| moc_sky_fraction | <code>float</code> |  | Fraction of the sky covers by the MOC associated to the HiPS – Format: real between 0 and 1 |

<a name="ANIMATION"></a>

## ANIMATION : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Inertia | <code>String</code> | Inertia animation |
| Interpolated | <code>String</code> | Interpolated animation |
| Path | <code>String</code> | Path animation |
| Segmented | <code>String</code> | Segmented animation |

<a name="CONTEXT"></a>

## CONTEXT : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Planet | <code>String</code> | Planet context |
| Sky | <code>String</code> | Sky context |

<a name="GLOBE"></a>

## GLOBE : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Planet | <code>String</code> | Planet |
| Sky | <code>String</code> | Sky |

<a name="LAYER"></a>

## LAYER : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| WMS | <code>String</code> | Web Map Service |
| WMTS | <code>String</code> | Web Map Tile Service |
| WMSElevation | <code>String</code> | Web Map Service for elevation |
| WCSElevation | <code>String</code> | Web Map Coverage for elevation |
| GeoJSON | <code>String</code> | GeoJSON |
| Vector | <code>String</code> | Vector |
| Atmosphere | <code>String</code> | Atmosphere |
| Bing | <code>String</code> | Microsoft BING |
| GroundOverlay | <code>String</code> | GroundOverlay |
| OSM | <code>String</code> | Open Street Map |
| TileWireframe | <code>String</code> | TileWireframe |
| HipsGrid | <code>String</code> | HipsGrid |
| CoordinateGrid | <code>String</code> | CoordinateGrid |
| Hips | <code>String</code> | Hierarchical Progressive Survey for images |
| HipsCat | <code>String</code> | Hierarchical Progressive Survey for catalogue |
| HipsFits | <code>String</code> | Hierarchical Progressive Survey for FITS |
| Moc | <code>String</code> | Multiple Order Coverage |
| OpenSearch | <code>String</code> | Open Search |
| Planet | <code>String</code> | Planet |

<a name="GEOMETRY"></a>

## GEOMETRY : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Point | <code>String</code> | Point |
| MultiPoint | <code>String</code> | MultiPoint |
| LineString | <code>String</code> | LineString |
| MultiLineString | <code>String</code> | MultiLineString |
| Polygon | <code>String</code> | Polygon |
| MultiPolygon | <code>String</code> | MultiPolygon |
| GeometryCollection | <code>String</code> | GeometryCollection |

<a name="PROJECTION"></a>

## PROJECTION : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Aitoff | <code>String</code> | Aitoff projection |
| August | <code>String</code> | August projection |
| Mercator | <code>String</code> | Mercator projection |
| Mollweide | <code>String</code> | Mollweide projection |
| Plate | <code>String</code> | Plate Carrée projection |
| Azimuth | <code>String</code> | Azimuthal projection |

<a name="CRS"></a>

## CRS : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Equatorial | <code>String</code> | Equatorial coordinate reference system |
| Galactic | <code>String</code> | Galactic coordinate reference system |
| WGS84 | <code>String</code> | EPSG:4326 coordinate reference system |
| Mars_2000 | <code>String</code> | IAU2000:49901 coordinate reference system |
| Mars_2000_old | <code>String</code> | IAU2000:49900 coordinaye reference system |

<a name="NAVIGATION"></a>

## NAVIGATION : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| AstroNavigation | <code>String</code> | 3D Navigation for sky |
| PlanetNavigation | <code>String</code> | 3D Navigation for planet |
| FlatNavigation | <code>String</code> | 2D Navigation for planet |

<a name="SERVICE"></a>

## SERVICE : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| FitsVisu | <code>String</code> | FITS visualization |
| Histogram | <code>String</code> | Histogram values from a FITS file |
| ImageProcessing | <code>String</code> | Image processing |
| MeasureToolSky | <code>String</code> | Tool to measure the distance between two points on the sky |
| MeasureToolPlanet | <code>String</code> | Tool to measure the distance between two points on a planet |
| MocBase | <code>String</code> | MOC service |
| MollweideViewer | <code>String</code> | Mollweide Viewer |
| PickingManager | <code>String</code> | Picking Manager |
| Samp | <code>String</code> | Samp |
| SelectionTool | <code>String</code> | Selection Tool |
| NameResolver | <code>String</code> | NameResolver |
| ReverseNameResolver | <code>String</code> | ReverseNameResolver |
| ExportTool | <code>String</code> | ExportTool |

<a name="HANDLER"></a>

## HANDLER : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Touch | <code>String</code> | Touch device |
| Keyboard | <code>String</code> | Keyboard device |
| Mouse | <code>String</code> | Mouse device |
| GoogleMouse | <code>String</code> | GoogleMouse device |

<a name="PROVIDER"></a>

## PROVIDER : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Constellation | <code>String</code> | Constellation |
| Json | <code>String</code> | Json |
| OpenSearch | <code>String</code> | OpenSearch |
| Planet | <code>String</code> | Planet |
| Star | <code>String</code> | Star |

<a name="MappingCrsHips2Mizar"></a>

## MappingCrsHips2Mizar : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| equatorial | <code>String</code> | Equatorial |
| galactic | <code>String</code> | Galactic |
| ecliptic | <code>String</code> | Ecliptic |

<a name="UTILITY"></a>

## UTILITY : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Fits | <code>String</code> | Fits utility |
| Intersection | <code>String</code> | Intersection utility |
| CreateStyle | <code>String</code> | CreateStyle utility |
| FeatureStyle | <code>String</code> | FeatureStyle utility |

<a name="ANIMATION_STATUS"></a>

## ANIMATION_STATUS : <code>object</code>
**Kind**: global namespace  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| STOPPED | <code>String</code> | animation is stopped |
| RUNNING | <code>String</code> | animation is running |
| PAUSED | <code>String</code> | animation is paused |

<a name="failCallback"></a>

## failCallback()
**Kind**: global function  
**Emits**: [<code>baseLayersError</code>](#Context+event_baseLayersError)  
<a name="handleFeatureCollection"></a>

## handleFeatureCollection(gwLayer, featureCollection)
Handles feature collection
   Recompute geometry from equatorial coordinates to geo for each feature
   Handle feature services
   Add gid

**Kind**: global function  

| Param | Description |
| --- | --- |
| gwLayer | Layer of feature |
| featureCollection | GeoJSON FeatureCollection |

<a name="addCustomColormap"></a>

## addCustomColormap(name, colors)
Create custom colormap with equidistant intervals

**Kind**: global function  

| Param | Description |
| --- | --- |
| name | Colormap name |
| colors | The array of colors defining the colormap(must have length at least >=2) |

<a name="generateColormap"></a>

## generateColormap()
Generate colormap

**Kind**: global function  
<a name="sendRequest"></a>

## sendRequest(geoPick, options)
Send request to reverse name resolver service for the given gepoint

**Kind**: global function  
**Emits**: <code>Mizar#plugin:not_found</code>  

| Param | Description |
| --- | --- |
| geoPick | Geographic position of point of interest |
| options | <li>success: Function called on success with the response of server as argument</li>        <li>error: Function called on error with the xhr object as argument</li> |

<a name="setContext"></a>

## setContext()
Set new context

**Kind**: global function  
<a name="init"></a>

## init(m, configuration)
Initialize ImageManagerCore

**Kind**: global function  

| Param | Description |
| --- | --- |
| m |  |
| configuration | <ul>          <li>sitoolsBaseUrl : the base sitools url used as proxy here      </ul> |

<a name="new_init_new"></a>

### new init(options)

| Param | Description |
| --- | --- |
| options | Configuration options        <ul>            <li>planet: planet</li>            <li>layers: Layers</li>        </ul> |

<a name="hideImage"></a>

## hideImage(featureData)
Hide image

**Kind**: global function  

| Param | Type |
| --- | --- |
| featureData | <code>Feature</code> | 

<a name="showImage"></a>

## showImage(featureData)
Show image

**Kind**: global function  

| Param | Type |
| --- | --- |
| featureData | <code>Feature</code> | 

<a name="removeImage"></a>

## removeImage(featureData)
Remove image from renderer

**Kind**: global function  
**Emits**: <code>Mizar#image:remove</code>  

| Param | Type |
| --- | --- |
| featureData | <code>Feature</code> | 

<a name="addImage"></a>

## addImage(featureData)
Start download of texture

**Kind**: global function  
**Emits**: <code>Mizar#image:add</code>  

| Param | Type |
| --- | --- |
| featureData | <code>Feature</code> | 

<a name="init"></a>

## init(options)
Histogram contructor

**Kind**: global function  

| Param | Description |
| --- | --- |
| options | Histogram options        <ul>            <li>canvas: The canvas context where to draw Histogram</li>            <li>image: The image which is represented by current histogram(required)</li>            <li>nbBins: Number of bins, representing the sampling of histogram(optional)</li>            <li>onUpdate: On update callback            <li>accuracy: The accuracy of histogram(numbers after floating point)            <li>paddingBottom: space at the bottom            <li>triangleHalfWidth: half width of the triangle to draw            <li>originX        </ul> |

<a name="new_init_new"></a>

### new init(options)

| Param | Description |
| --- | --- |
| options | Configuration options        <ul>            <li>planet: planet</li>            <li>layers: Layers</li>        </ul> |

<a name="init"></a>

## init(options, $dl, $histoElmt, $cutOutElmt)
Init ImageProcessingCore

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| options |  | <ul>            <li>feature: The feature to process            <li>layer: The layer to which the feature belongs to            <li>disable: Disable callback</li>            <li>unselect: Unselect callback</li>        </ul> |
| $dl | <code>HTMLElement</code> | dialogElement |
| $histoElmt | <code>HTMLElement</code> | histogramElement |
| $cutOutElmt | <code>HTMLElement</code> | cutOutElement |

<a name="new_init_new"></a>

### new init(options)

| Param | Description |
| --- | --- |
| options | Configuration options        <ul>            <li>planet: planet</li>            <li>layers: Layers</li>        </ul> |

<a name="addPickableLayer"></a>

## addPickableLayer(layer)
Add pickable layer to the pickableLayers list

**Kind**: global function  

| Param | Type |
| --- | --- |
| layer | [<code>AbstractLayer</code>](#AbstractLayer) | 

<a name="fxyf"></a>

## fxyf()
Function describing a location on the sphere

**Kind**: global function  
<a name="maxPixrad"></a>

## maxPixrad() ⇒
Returns the maximum angular distance between a pixel center and its
         corners.

**Kind**: global function  
**Returns**: number angular distance between a pixel center and its
         corners.  
<a name="nside2order"></a>

## nside2order()
Static function
   Convert nside to order
   (ilog2(nside))

**Kind**: global function  
<a name="lonLat2pix"></a>

## lonLat2pix(order, lon, lat)
Returns pixel index of point on sphere

**Kind**: global function  

| Param | Description |
| --- | --- |
| order | Tile order |
| lon | Longitude |
| lat | Latitude |

<a name="getChildren"></a>

## getChildren()
Create the children of the given pixel

**Kind**: global function  
<a name="getPixRes"></a>

## getPixRes(nside) ⇒
calculates angular resolution of the pixel map in arc seconds.

**Kind**: global function  
**Returns**: double resolution in arcsec  

| Param |
| --- |
| nside | 

<a name="serviceRegistryCallback"></a>

## serviceRegistryCallback : <code>function</code>
This callback function.

**Kind**: global typedef  

| Param | Type |
| --- | --- |
| url | <code>string</code> | 

<a name="toggleContextCallback"></a>

## toggleContextCallback : <code>function</code>
Callback after the context switches.

**Kind**: global typedef  

| Param | Type |
| --- | --- |
| contextManager | [<code>Mizar</code>](#Mizar) | 

<a name="serviceRegistryCallback"></a>

## serviceRegistryCallback : <code>function</code>
This callback function.

**Kind**: global typedef  

| Param | Type |
| --- | --- |
| url | <code>string</code> | 

<a name="toggleContextCallback"></a>

## toggleContextCallback : <code>function</code>
Callback after the context switches.

**Kind**: global typedef  

| Param | Type |
| --- | --- |
| contextManager | [<code>Mizar</code>](#Mizar) | 

<a name="layerCallback"></a>

## layerCallback : <code>function</code>
This callback allows to transform FeatureCollection from a GeoJson.

**Kind**: global typedef  

| Param | Type |
| --- | --- |
| FeatureCollection | <code>data</code> | 

<a name="onreadyCallback"></a>

## onreadyCallback : <code>function</code>
Callback when the layer is ready.

**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| Bing | <code>BingLayer</code> | layer |

<a name="navigationCallback"></a>

## navigationCallback : <code>function</code>
Callback at the end of animation (when stop method is called).

**Kind**: global typedef  
