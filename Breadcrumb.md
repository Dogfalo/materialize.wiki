Enable transparent breadcrumbs by adding the following CSS in your `/client/lib` directory if you are using `materialize:materialize` package

    nav.clean{
        background: none;
        box-shadow: none;
    }

    .breadcrumb:before {
        color: rgba(0,0,0,0.7);
    }

    .breadcrumb, .breadcrumb:last-child {
       color: rgba(0,0,0,1);
    }