## Splitting the pattern into 4 parts ##
### Step 1 ###
```mermaid
flowchart BT
    subgraph Steps
        S1(((1)))
        S2(((2)))
        S3(((3)))
        S4(((4)))
        S5(((5)))
        S6(((6)))
        S7(((7)))
        S8(((8)))
        S9(((9)))
        S10(((10)))
        S11(((11)))
        S12(((12)))
        S13(((13)))
        S14(((14)))
        S15(((15)))
        S16(((16)))
    end
    subgraph SC_1["Step Components"]
        direction BT
        SC1_1("Jump 1")
        %%SC1_2("Component Spark 444") o--o SC1_1
        %%SC1_3("Idk") o--o SC1_2
        %%SC1_4(" ") o--o SC1_3
        %%SC1_5(" ") o--o SC1_4
    end
        subgraph SC_2["Step Components"]
        direction BT
        SC2_1("Jump 2")
        %%SC2_2("Component Spark 444") o--o SC2_1
        %%SC2_3("Idk") o--o SC2_2
        %%SC2_4(" ") o--o SC2_3
        %%SC2_5(" ") o--o SC2_4
    end
        subgraph SC_3["Step Components"]
        direction BT
        SC3_1("Jump 3")
        %%SC3_2("Component Spark 444") o--o SC3_1
        %%SC3_3("Idk") o--o SC3_2
        %%SC3_4(" ") o--o SC3_3
        %%SC3_5(" ") o--o SC3_4
    end
    subgraph SC_4["Step Components"]
        direction BT
        SC4_1("Jump 4")
        %%SC4_2("Component Spark 444") o--o SC4_1
        %%SC4_3("Idk") o--o SC4_2
        %%SC4_4(" ") o--o SC4_3
        %%SC4_5(" ") o--o SC4_4
    end
    SC_1 o--> S4
    SC_2 o--> S8
    SC_3 o--> S12
    SC_4 o--> S16
```

### Step 2 ###
```mermaid
flowchart BT
    subgraph Steps
        S1(((1)))
        S2(((2)))
        S3(((3)))
        S4(((4)))
        S5(((5)))
        S6(((6)))
        S7(((7)))
        S8(((8)))
        S9(((9)))
        S10(((10)))
        S11(((11)))
        S12(((12)))
        S13(((13)))
        S14(((14)))
        S15(((15)))
        S16(((16)))
    end
    subgraph SC_1["Step Components"]
        direction BT
        SC1_1("Component Spark 444")
    end
    SC_1 o--> S4 & S8 & S12 & S16
```