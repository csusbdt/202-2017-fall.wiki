These are some notes about SDL that I may use for lecture.

## Initialization

~~~
if (SDL_Init(SDL_INIT_VIDEO) != 0) {
    std::cout << "SDL Error: " << SDL_GetError() << std::endl;
    return 1;
}
~~
