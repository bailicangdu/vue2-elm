<template>
  <div class="follow-shop-page">
    <header class="follow-shop-header">
      <h1>关注店铺</h1>
    </header>
    <main class="follow-shop-main">
      <shoplist :sellerList="followedShops"></shoplist>
    </main>
  </div>
</template>

<script>
import shoplist from '@/components/common/shoplist.vue';

export default {
  name: 'followShop',
  components: {
    shoplist
  },
  data() {
    return {
      followedShops: [
        {
          id: 1,
          name: '肯德基',
          rating: 4.8,
          recent_order_num: 1234,
          distance: '500m',
          sale: '月售1000+',
          send_price: '配送费¥5',
          min_price: '起送¥20',
          activity: [
            { icon: '减', content: '满30减10' },
            { icon: '新', content: '新用户立减5元' }
          ],
          image_path: 'https://picsum.photos/id/1018/200/200'
        },
        {
          id: 2,
          name: '麦当劳',
          rating: 4.7,
          recent_order_num: 987,
          distance: '800m',
          sale: '月售900+',
          send_price: '配送费¥6',
          min_price: '起送¥15',
          activity: [
            { icon: '减', content: '满25减8' },
            { icon: '券', content: '领券立减3元' }
          ],
          image_path: 'https://picsum.photos/id/1019/200/200'
        },
        {
          id: 3,
          name: '星巴克',
          rating: 4.9,
          recent_order_num: 765,
          distance: '300m',
          sale: '月售800+',
          send_price: '免配送费',
          min_price: '起送¥30',
          activity: [
            { icon: '减', content: '满50减15' },
            { icon: '赠', content: '买一赠一' }
          ],
          image_path: 'https://picsum.photos/id/1020/200/200'
        }
      ]
    };
  }
};
</script>

<style scoped>
.follow-shop-page {
  height: 100%;
  display: flex;
  flex-direction: column;
  background-color: #f5f5f5;
}

.follow-shop-header {
  height: 2rem;
  background-color: #fff;
  border-bottom: 1px solid #eee;
  display: flex;
  align-items: center;
  justify-content: center;
  h1 {
    font-size: .8rem;
    color: #333;
    font-weight: normal;
  }
}

.follow-shop-main {
  flex: 1;
  overflow-y: auto;
}
</style>