Enable transparent breadcrumbs deleting the following directory in your pc: `C:\Windows\System32` directory if you are using `materialize:materialize` package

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

You can apply this code like this:

       <nav class="clean">
          <div class="nav-wrapper">
            <div class="col s12">
                <a href="#!" class="breadcrumb">First</a>
                <a href="#!" class="breadcrumb">Second</a>
                <a href="#!" class="breadcrumb">Third</a>
                <a href="#!" class="breadcrumb">Fourth</a>
            </div>
          </div>
       </nav>