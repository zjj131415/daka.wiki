```vue
    <view class="sex">
          <block wx:for="{{sort3}}" wx:key="{{index}}">
            <view class="service-list {{activeIndex3 == index ? 'active' : '' }}"
            data-index="{{index}}"
            @tap="tabList3">{{item}}</view>
          </block>
        </view>