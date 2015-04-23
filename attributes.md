What make xml very powerful is not just custom datatypes (YAML can do that), but also attributes.

    <step number="3">Connect A to B.</step>
    <div class="inner greeting-box" >Hello!</div>

Is there any similar mechanism in YAML? If not, then this might be some approach to include such data


    e: (!complex type=rad ) 123/_32 # use quotes for attribute values if not a single word or number attribute.

    e: (!complex) 123/_32 {type:rad}

    e: (!complex {type:rad} ) 123/_32 # Looks a bit messy.

I think the first option looks most practical. Less chance of confusion with the values.