# **Basic Generator**

It produces RF burning solid fuels. 

![enter image description here](http://i.imgur.com/8F7OM8r.png)

###**Fuels**
The fuels are the same as those of the furnace.

| Fuel        | Total RF |
|-------------|----------|
| Coal        | 32000    |
| Charcoal    | 16000    |
| Blaze Rod   | 48000    |
| Wood Planks | 6000     |
| Wooden Tool | 4000     |
| ...         | ...      |


###**Energy Production**
Basic Generator produces energy up to 80 RF/t following these rules:

 1. If its internal buffer is filled less than half, it reaches the half at maximum rate (80 RF/t)
 2. If it's filled more than half, it produces only what is required
 3. If it's filled more than half, and there is no request for energy, it produces the minimum rate (1 RF/t).
 4. If it's full, it finish burning the fuel without taking a new one.

You can see what the generator is doing through the GUI.

![enter image description here](http://i.imgur.com/WltZe4N.png)

###**Known Issues**
With the **1.1 version** the energy is given sequentially  (So, there is no equal distribution)