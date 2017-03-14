
$(function () {
			var pageOption = {
				bindId: "pagination",	//必填（绑定的id）
				pageCount: 19,	//必填（总页数）
				pageIndex: 6,	//选填（当前页数）默认为1
				callback: function (pageIndex) { //选填（点击页码按钮后的回调函数，pageIndex为当前点击的页码）如果不填，默认不执行操作
					console.log(pageIndex);
					goThisPage(pageIndex);
				},

				homePageText: '首页',	//选填（显示的首页按钮文本）默认为'[首页]'
				homePageShow: true,		//选填（首页按钮是否显示）默认为true
				endPageText: '末页',		//选填（显示的末页按钮文本）默认为'[末页]'
				endPageShow: true,		//选填（末页按钮是否显示）默认为true
				prevText: 'Prev',		//选填（上一页按钮显示文本）默认为'[上一页]'
				nextText: 'Next',		//选填（下一页按钮显示文本）默认为'[下一页]'
				prevShow: true,			//选填（上一页按钮是否显示）默认为true
				nextShow: true,			//选填（下一页按钮是否显示）默认为true
				ellipseText: '...',		//选填（省略的页数用什么文字表示）默认为'...'
				jumpShow: false,		//选填（跳转按钮选项是否显示）默认为true
				maxNumDisplay: 5		//选填（连续分页主体部分显示的最大分页条目数）默认为10
			};

			yPagination.html(pageOption);

			function goThisPage(pageIndex) {

				//do something...

				pageOption.pageIndex = pageIndex;
				yPagination.html(pageOption);
			}
		})