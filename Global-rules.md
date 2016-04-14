Global rules are added at the start of the CSS file.

##What makes a global rule?#
Something that is absolute. Can be one or more declarations but will never change. For instance this would not be a global rule:

    .rule
    {
    width:70px;
    height:80px
    }

As the widths could change. Accesptable global rules are absolutes such as:

    .font38
    {
    font-size:38px
    }
    .alignleft
    {
    float:left;
    }
    bold
    {
    font-weight:800;
    }

Global rules can be normal ones (such as bold, italic, floats) or of your own making (font sizes, border-color) but they should **never** be changed. If it doesnt fit; make a new rule.