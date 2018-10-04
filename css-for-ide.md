
.nav-tabs > li.active > #gLayoutTab_Terminal:before, .nav-tabs > li.active > #gLayoutTab_Terminal:after {
    background: #fff;
}

li.active > #gLayoutTab_Terminal {
    background: #fff;
}

.nav-tabs > #gLayoutLi_Terminal.active:before {
    -webkit-box-shadow: 3px 0 0 0 #fff;
    box-shadow: 3px 0 0 0 #fff;
}

.terminal {
    background-color: #FFF !important;
    overflow-y: auto;
}

.xterm-viewport {
    background-color: #FFF!important;
    overflow-y: auto;
}

span {
    font-family: "Source Code Pro";
    font-size: 11px;
    line-height: 1.3;
    color: #000 !important;
}

/* safari & chrome */
.terminal ::-webkit-scrollbar-track {
	-webkit-border-radius: 5px;
	        border-radius: 5px;
	background: #FFF;
}
.terminal ::-webkit-scrollbar-thumb {
	background: #eee;
	border: #eee;
}

.terminal:not(.focus) .terminal-cursor {
	outline: 0;
	outline-offset: 0;
    background-color: #00000070 !important;
}
