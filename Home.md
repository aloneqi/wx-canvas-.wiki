Welcome to the wx-canvas- wiki!
使用方法

*目标js文件引用方式 import { SelectInterval } from '层级目录/selectInterval';
 * 目标js文件onLoad(){}里面要一下写入例如: this.selectInterval = new selectInterval({属性});
 * 对象的属性有
 * canvasId,值必须是canvas组件的canvas-id属性的值  是String类型(必要)
 * 
 * canvasHeight,值必须是当前画布的高度 是Number类型(必要)
 *
 * Xaxis值为一个对象,例如{
 * 				left:30, 横条的开头
 * 				right:345, 横条的终点
 *     		}(right必须大于left,如果不传有默认值)
 * 
 * bothEndsNear值为一个Number,可以设置刻度值和尺度点距离横条的开头与终点的距离,不传默认居中;
 *
 * decimalPoint值为一个Number,刻度值/decimalPoint,可以使刻度值变小数,必须是10的倍数;
 *
 * rightSliderStop值为一个Boolean,可以不传;
 * 
 * scale,刻度值Array类型,取值以一个不变数为常量不断递增,数组任何两个前后值相减要恒等于这个常量,
 * 如果数组第一个值不是0,会默认在数组前面添加一个0,但是0这个值不会在canvas上显示,(当数组长度是2的时候,
 * 可以设置任意大于零的数值,但第二个值必须大于第一个值);
 * 
 * Yaxis,刻度值Array类型,第一个值是绘制的横条的起始高度,第二个值是横条本身的高度(如果不传默认[125,5])
 * 
 * showTitle,值为一个对象,例如{
				name:'万',String类型用作设置单位
				size:15,标签字体大小Number类型
				positionX:50,标签字体在canvas横向的位置Number类型
				positionY:90 标签字体在canvas纵向的位置Number类型
			}(如果不传不会显示头部标签)

 * scaleIn,值为一个对象,例如{
                name:'万',String类型,用作设置单位
				size:10,控制刻度值字体的大小,Number类型
				valueY:108,刻度值在canvas纵坐标的位置,Number类型
				pointY:113尺度点在canvas纵坐标的位置,Number类型
			}(如果不传不会显示刻度值)
 * colour,值为一个对象,例如{
 					title:'#1384e0',头部标签的字体颜色,String类型
 					colorBar:['#e5e5e5','#1384e0'],横条的颜色,Array类型,第一个是横条的底色,第二个是取值范围的颜色
 					roundColor:['#ffffff','#e5e5e5'],圆圈颜色,Array类型,第一个是圆的颜色,第二个是圆的边框颜色
 					scale:'#1384e0'刻度数值的字体颜色
 				}(如果不传会显示上面的默认参数)

 * selectedInterval,值为一个对象,例如{
			 					min:5,刻度值,
			 					max:45,刻度值,
							}(min不能大区等于max,如果不传只会显示在横条的两端)
 * 
 * image,值为一个对象,例如{
				url:'../../assets/image/spot-b.png',图片的本地路径,String类型
				width:16,设置图片的宽度,Number类型
				height:20设置图片的高度,Number类型
			}(如果不传不会显示图片)

 * round,值为一个对象,例如{
					radius:10,圆的半径,Number类型
					edgeLine:2圆的边框,Number类型
				}(如果不传会默认圆的半径为10,边框为2)
 * 
 * followValue,值为一个对象,例如{
 				color:'#000000',String类型
 				size:10,设置字体大小,Number类型
 				height:151随数值在canvas纵向的位置,Number类型
 			}(如果不传不会显示跟随数值)

 *Page({})里面创建如下属性 必须
 * 	自定义(e){ bindtouchstart
		this.selectInterval.move(e.changedTouches[0].x,e.changedTouches[0].y);
	},
	自定义(e){ bindtouchmove
		this.selectInterval.meter(e.changedTouches[0].x);
	},
	自定义(e){ bindtouchend
		this.selectInterval.texthints((min,max)=>{
			参数min/max返回的值是最小/大价格,超过最大值max返回null
			console.log(min,max);
		});
	},
 * 
 *<canvas canvas-id="canvas" bindtouchstart="自定义" bindtouchmove="自定义" bindtouchend="自定义"></canvas>
 * 画布css样式width:100%;box-sizing: border-box;height: 自定义rpx;
