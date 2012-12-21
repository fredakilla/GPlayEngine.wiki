Use the `gameplay::SpriteBatch` and `gameplay::Font` classes to integrate simple 2-D sprite and text rendering for both 2-D and 3-D games.

## Binary encoding fonts

The first thing to do is to create or find a TrueType font that you want to use. There are a number of sites on the web that offer `.TTF` files to purchase, or tools to make them yourself.

Next, you'll want to binary encode your TrueType font to a binary format via gameplay-encoder to produce a binary file. To do this run the following command with your gameplay-encoder executable:

```bash
gameplay-encoder -s 28 airstrip.ttf
```

## Drawing text and images

The following code sample illustrates how to render an image and text together:

```c++
void MyGame::initialize()
{
    // Create your sprite batch and font and associate resources
    _batch = SpriteBatch::create("res/image.png");
    _font = Font::create("res/airstrip28.gpb");
}

void MyGame::render(float elapsedTime)
{
    // Clear the frame buffer
    clear(CLEAR_COLOR_DEPTH, Vector4(0, 0, 0, 1), 1.0f, 0);
 
    // Draw your sprites (we will only draw one now
    _batch->start();
    _batch->draw(Rectangle(0, 0, WINDOW_WIDTH, WINDOW_HEIGHT), 
                 Rectangle(0, 0, WINDOW_WIDTH, WINDOW_HEIGHT), Vector4::one());
    _batch->finish();
 
    // Draw the text at position 20,20 using red color
    _font->start();
    char text[1024];
    sprintf(text, "FPS:%d", Game::getFrameRate());
    _font->drawText(text, 20, 20, Vector4(1, 0, 0, 1), _font->getSize());
    _font->finish();
}
 
void MyGame::finalize()
{
    // Use built-in macros to clean up our resources.
    SAFE_DELETE(_batch);
    SAFE_RELEASE(_font);
}
```

## Batch, batch, batch

You'll notice that the `gameplay::SpritchBatch` and `gameplay::Font` code sequences above both have a common flow to them. The developer performs a call to start() followed by drawing operations and finishing with a call to finish(). This is to support batching or combining drawing operations into a single hardware rendering call.
