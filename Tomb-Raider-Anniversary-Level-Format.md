Here's what I've been able to figure out so far about the TRA level format.
This is just the 010 Editor binary template file for now.

```
struct FileHeader
{
    byte    unknown[0x810];
    byte    enic[4];                            // ENIC header
    uint32  version;                            // 5
    uint32  data_size;
    byte    header_data[data_size - 4];
    uint32  mystery_data_size;
    byte    mystery_data[mystery_data_size];
};

struct Object
{
    struct Header
    {
        uint32 more;
        if (more != 0)
        {
            byte header[12];
        }
    };

    Header header;
    if (header.more != 0)
    {
        uint32 data_size;
        uint32 index;
        byte unknown2[data_size - 4];
    }
};

struct Objects
{
    while(true)
    {
        Object object;   
        if (object.header.more == 0)
        {
            break;
        }
    }
};

struct Mystery
{
    uint32 head;
    uint32 big_size;
    byte unknown[8];
    uint32 smaller_size;
    if (big_size - 4 >= 28)
    {
        uint32 unknownx;
        byte unknown2[12];
        float x;
        float y;
        float z;
        byte data[big_size - 32];
    }
    else
    {
        byte data[big_size - 4];
    }
};

struct Mysteries
{
    while(!FEof())
    {
        Mystery mystery;
    }
};

FileHeader  fileHeader;
Objects     objects;
FSkip(-4);
Mysteries   mysteries;
```