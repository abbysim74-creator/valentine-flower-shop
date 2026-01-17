🌹 马来西亚情人节花店 Landing Page 策划方案本方案基于电商大促视觉逻辑，结合马来西亚本地市场（KL/Selangor）的消费习惯，旨在打造一个高转化、充满浪漫氛围的情人节营销单页。1. 🎨 品牌视觉规范 (Design System)元素规格说明主色调#FCE4EC (腮粉色)用于全站大面积背景，营造浪漫基调强调色#FF8AAB (柔粉红)用于主标题、CTA 按钮、核心价格功能色#1A535C (深翡翠绿)用于优惠券区域、底部保障栏，增加信任感主字体Playfair Display衬线体，用于 H1/H2 标题，体现高级感副字体Inter / Arial无衬线体，用于正文及产品参数2. 🏗️ 页面结构策划 (Section Breakdown)Section 1: Hero Banner (首屏告白)视觉： 采用“流线型”背景切换，放置 2026 年度主打款花束。文案： * H1: 爱，是此时此刻的盛放 (Love Blooms Now)H2: 2026 情人节限定：让每一朵花都成为告白的注脚。布局： 居中对齐，底部衔接波浪型分割线。Section 2: Promo Bar (早鸟优惠)视觉： 深色色块（#1A535C），模拟截图中的优惠领取区。内容： * 左侧： Early Bird Discount (立减 RM20)右侧： 满减券领取 (RM299-30 / RM499-60)目的： 锁定早期订单，缓解 2/14 的配送压力。Section 3: Star Products (主打爆款)视觉： 2x2 网格布局，白色卡片，带有轻微阴影（Card Shadow）。选品： 99朵红玫瑰、郁金香抱抱桶、永生花礼盒。文案： 价格突出显示（RM XXX），附带“立即抢购”红色心型按钮。Section 4: Trust & Service (配送保障)视觉： 三栏图标式布局。核心卖点： * KL & Selangor 快速配送。新鲜空运花材。匿名代送惊喜服务。3. 💻 技术实现说明 (CSS Framework)布局逻辑桌面端： 采用 max-width: 1200px 居中限制，利用 position: absolute 在侧边装饰浮动的花瓣 PNG，复刻截图的呼吸感。移动端： 所有 Grid 布局转为 flex-direction: column。优惠券区域改为垂直堆叠，按钮高度不低于 48px 以便单手点击。核心样式代码片段CSS/* 标题样式 */
.hero-title {
  font-family: 'Playfair Display', serif;
  background: linear-gradient(to right, #FF8AAB, #F06292);
  -webkit-background-clip: text;
  color: transparent;
}

/* 优惠券容器 */
.coupon-box {
  background: #1A535C;
  border-radius: 12px;
  display: flex;
  justify-content: space-around;
  padding: 20px;
}

/* 响应式调整 */
@media (max-width: 768px) {
  .product-grid { grid-template-columns: 1fr; }
}
4. 🇲🇾 马来西亚本地化建议 (Marketing Tips)多语言融合： 标题使用中文，小字副标题可保留英文（如：Available for KL & Selangor Delivery）。付款方式展示： 在底部放置 GrabPay, Touch 'n Go eWallet, FPX 的图标，增加支付信任度。紧迫感引导： 加入实时倒计时插件 —— "Distance from Valentine's Day: 12 Days 04:22:10"。5. 📂 准备素材清单图片： 4-6 张高画质主打花束图（建议去底，方便做层叠效果）。装饰： 3-5 个透明背景的花瓣/叶子 PNG 插画。文案： 准备好各档位的满减金额。帮我跟着 @readme.md ，我们要实现一个landing page （记得要make sure 手机版的体验感） ，我们一个个section guide 我完成
