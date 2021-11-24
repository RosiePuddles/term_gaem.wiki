> There are 2 types of ingredients, base and compound. Base ingredients come from input nodes, compound ingredients are made from other ingredients.

# Base ingredients

- Pink
- Hot
- Cold
- Cat
- Milk
- Water

# Compound ingredients

- Coffee
  - Hot+Water+Milk in a comb1(1+)
- Metal
  - Coffee+Cat+Pink in a comb2(1+)
- Other metal
  - Hot+Metal in a comb1(2+)
- Vodka
  - Pink+Cold+Milk in a comb1(2+)

Here, the ingredients are given as well as the machine requirements. They follow the parent <machine name>(<level>). The level can be one of the following:
- \<number>+ = Minimum level of \<number>
- \<number1>-\<number2> = Range of \<number1> to \<number2> inclusive
- \<number> = Only level \<number>
