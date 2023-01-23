## Processing Input

The engine provides options for the developer to handle both keyboard and mouse input. The core functions for processing these user inputs are located in ```Input.cpp```.

Once input has been processed, they should ideally be handled by the event system, to ensure that the input system remains decoupled from the other engine systems.

### Keyboard Input

```cpp
void Input::UpdateKeyboard( const float dt )
{
    // Handle input for single key presses
    while ( !m_keyboard.KeyBufferIsEmpty() )
    {
        Keyboard::KeyboardEvent kbe = m_keyboard.ReadKey();
	unsigned char keycode = kbe.GetKeyCode();
    }

    // Handle character input (used by 'Input' widget)
    while ( !m_keyboard.CharBufferIsEmpty() )
    {
        unsigned char keycode = m_keyboard.ReadChar();
    }

    // Handle continuous key presses
    if ( m_keyboard.KeyIsPressed( 'W' ) )
        EventSystem::Instance()->AddEvent( EVENTID::PlayerUp );
}
```

### Mouse Input



```cpp
void Input::UpdateMouse( const float dt )
{
    // update camera orientation
    while ( !m_mouse.EventBufferIsEmpty() )
    {
        Mouse::MouseEvent me = m_mouse.ReadEvent();
        if ( me.GetType() == Mouse::MouseEvent::EventType::RawMove )
        {
            // Raw mouse movement
        }

        if ( me.GetType() == Mouse::MouseEvent::EventType::LPress )
	{
	    // Left mouse button pressed
	}
	else if ( me.GetType() == Mouse::MouseEvent::EventType::LRelease )
	{
	    // Left mouse button released
	}
    }
}
```