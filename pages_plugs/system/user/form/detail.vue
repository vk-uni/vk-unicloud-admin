<!-- 此处 :destroy-on-close="false" 必须是 false，否则关闭弹窗后复杂布局再次打开容易闪烁 -->
<template>
  <vk-data-dialog
    v-model="value.show"
    :title="page.title"
    top="4vh"
    :width="page.width"
    :destroy-on-close="false"
    custom-class="vk-user-detail-dialog"
    mode="form"
    @open="onOpen"
    @closed="onClose"
  >
    <div v-loading="page.loading">
      <div v-if="detailData._id" class="detail-panel">
        <div class="profile-header">
          <div class="profile-user">
            <el-avatar :size="70" class="profile-avatar" :src="detailData.avatar" icon="el-icon-user-solid"></el-avatar>
            <div class="profile-content">
              <div class="profile-title">
                <span class="profile-name">{{ displayName }}</span>
                <el-tag :type="statusInfo.tagType" size="mini">{{ statusInfo.label }}</el-tag>
                <div class="profile-roles tag-list">
                  <el-tag disable-transitions v-for="item in roleTagList" :key="item.value" size="mini" effect="plain">{{ item.label }}</el-tag>
                  <span v-if="roleTagList.length === 0" class="summary-empty">暂无角色</span>
                </div>
              </div>
              <div class="profile-meta">
                <div class="profile-field">
                  <span class="detail-info-label">用户名：</span>
                  <div class="detail-value">
                    {{ displayValue(detailData.username) }}
                    <el-button
                      v-if="vk.pubfn.isNotNull(detailData.username)"
                      type="text"
                      class="icon-button copy-button"
                      icon="el-icon-document-copy"
                      title="复制用户名"
                      @click="copyText(detailData.username)"
                    ></el-button>
                  </div>
                </div>
                <div class="profile-field">
                  <span class="detail-info-label">用户 ID：</span>
                  <div class="detail-value">
                    {{ detailData._id }}
                    <el-button type="text" class="icon-button copy-button" icon="el-icon-document-copy" title="复制用户 ID" @click="copyText(detailData._id)"></el-button>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div class="profile-actions">
            <el-button type="primary" @click="onEditUser">编辑用户</el-button>
            <el-button @click="onBindRole">授权角色</el-button>
            <el-button @click="onResetPassword">重置密码</el-button>
          </div>
        </div>

        <el-tabs v-model="activeTab" class="detail-tabs">
          <el-tab-pane label="基础信息" name="base">
            <div class="detail-grid">
              <div class="detail-main">
                <section class="detail-card detail-card-basic">
                  <div class="detail-card-title">基本资料</div>
                  <div class="detail-info-grid">
                    <div class="detail-info-item">
                      <span class="detail-info-label">手机号：</span>
                      <div class="detail-value">
                        {{ displayValue(detailData.mobile) }}
                        <template v-if="vk.pubfn.isNotNull(detailData.mobile)">
                          <el-button type="text" class="icon-button copy-button" icon="el-icon-document-copy" title="复制手机号" @click="copyText(detailData.mobile)"></el-button>
                          <el-tag :type="Number(detailData.mobile_confirmed) === 1 ? 'success' : 'info'" size="mini">
                            {{ Number(detailData.mobile_confirmed) === 1 ? '已验证' : '未验证' }}
                          </el-tag>
                        </template>
                      </div>
                    </div>
                    <div class="detail-info-item">
                      <span class="detail-info-label">性别：</span>
                      <span class="detail-info-value">{{ genderText }}</span>
                    </div>
                    <div class="detail-info-item">
                      <span class="detail-info-label">邮箱：</span>
                      <div class="detail-value">
                        {{ displayValue(detailData.email) }}
                        <template v-if="vk.pubfn.isNotNull(detailData.email)">
                          <el-button type="text" class="icon-button copy-button" icon="el-icon-document-copy" title="复制邮箱" @click="copyText(detailData.email)"></el-button>
                          <el-tag :type="Number(detailData.email_confirmed) === 1 ? 'success' : 'info'" size="mini">
                            {{ Number(detailData.email_confirmed) === 1 ? '已验证' : '未验证' }}
                          </el-tag>
                        </template>
                      </div>
                    </div>
                    <div class="detail-info-item">
                      <span class="detail-info-label">所属应用：</span>
                      <div class="tag-list">
                        <el-tag disable-transitions v-for="item in appTagList" :key="item.value" size="mini">{{ item.label }}</el-tag>
                        <span v-if="appTagList.length === 0">全部应用</span>
                      </div>
                    </div>
                    <div class="detail-info-item full-row">
                      <span class="detail-info-label">用户标签：</span>
                      <div class="tag-list">
                        <el-tag disable-transitions v-for="item in userTagList" :key="item" size="mini" type="success" class="user-tag">{{ item }}</el-tag>
                        <span v-if="userTagList.length === 0" class="summary-empty">暂无标签</span>
                        <el-button type="text" class="icon-button" icon="el-icon-edit-outline" title="编辑标签" @click="onEditTags"></el-button>
                      </div>
                    </div>
                    <div class="detail-info-item full-row">
                      <span class="detail-info-label">备注：</span>
                      <div class="detail-value">
                        {{ displayValue(detailData.comment) }}
                        <el-button type="text" class="icon-button" icon="el-icon-edit-outline" title="编辑备注" @click="onEditComment"></el-button>
                      </div>
                    </div>
                  </div>
                </section>
                <section class="detail-card detail-card-register">
                  <div class="detail-card-title">注册与登录</div>
                  <div class="detail-info-grid">
                    <div class="detail-info-item">
                      <span class="detail-info-label">注册时间：</span>
                      <span class="detail-info-value">{{ formatTime(detailData.register_date) }}</span>
                    </div>
                    <div class="detail-info-item">
                      <span class="detail-info-label">最后登录：</span>
                      <span class="detail-info-value">{{ formatTime(detailData.last_login_date) }}</span>
                    </div>
                    <div class="detail-info-item">
                      <span class="detail-info-label">注册 IP：</span>
                      <span class="detail-info-value">{{ displayValue(detailData.register_ip) }}</span>
                    </div>
                    <div class="detail-info-item">
                      <span class="detail-info-label">最后登录 IP：</span>
                      <span class="detail-info-value">{{ displayValue(detailData.last_login_ip) }}</span>
                    </div>
                  </div>
                </section>
                <section class="detail-card">
                  <div class="detail-card-title">邀请信息</div>
                  <div class="detail-info-grid">
                    <div class="detail-info-item">
                      <span class="detail-info-label">邀请码：</span>
                      <div class="detail-value">
                        {{ displayValue(detailData.my_invite_code) }}
                        <el-button
                          v-if="vk.pubfn.isNotNull(detailData.my_invite_code)"
                          type="text"
                          class="icon-button copy-button"
                          icon="el-icon-document-copy"
                          title="复制邀请码"
                          @click="copyText(detailData.my_invite_code)"
                        ></el-button>
                      </div>
                    </div>
                    <div class="detail-info-item">
                      <span class="detail-info-label">邀请人：</span>
                      <div>{{ inviterName }}</div>
                    </div>
                    <div class="detail-info-item">
                      <span class="detail-info-label">邀请人 ID：</span>
                      <div class="detail-value">
                        {{ inviterId }}
                        <el-button
                          v-if="inviterId !== '-'"
                          type="text"
                          class="icon-button copy-button"
                          icon="el-icon-document-copy"
                          title="复制邀请人 ID"
                          @click="copyText(inviterId)"
                        ></el-button>
                      </div>
                    </div>
                    <div class="detail-info-item">
                      <span class="detail-info-label">受邀时间：</span>
                      <div>{{ formatTime(detailData.invite_time) }}</div>
                    </div>
                    <div class="detail-info-item">
                      <span class="detail-info-label">邀请人锁定：</span>
                      <el-tag :type="inviterLockInfo.tagType" size="mini">{{ inviterLockInfo.label }}</el-tag>
                    </div>
                  </div>
                </section>
              </div>
              <div class="detail-aside">
                <section class="detail-card">
                  <div class="detail-card-title">第三方账号</div>
                  <div class="third-party-list">
                    <div v-for="item in thirdPartyRows" :key="item.key" class="third-party-item">
                      <vk-data-icon :name="item.iconClass" :size="18" :class="item.className"></vk-data-icon>
                      <span class="platform-label">{{ item.label }}</span>
                      <span v-if="item.isBound" class="account-bound">
                        <i class="el-icon-circle-check"></i>
                        已绑定
                      </span>
                      <span v-else class="summary-empty">未绑定</span>
                    </div>
                  </div>
                </section>
                <section class="detail-card detail-card-social">
                  <div class="social-info">
                    <div class="detail-card-title">社交信息</div>
                    <div class="detail-info-grid">
                      <div class="detail-info-item">
                        <span class="detail-info-label">手机号：</span>
                        <div class="detail-value">
                          {{ displayValue(socialInfo.mobile) }}
                          <el-button
                            v-if="vk.pubfn.isNotNull(socialInfo.mobile)"
                            type="text"
                            class="icon-button copy-button"
                            icon="el-icon-document-copy"
                            title="复制社交手机号"
                            @click="copyText(socialInfo.mobile)"
                          ></el-button>
                        </div>
                      </div>
                      <div class="detail-info-item">
                        <span class="detail-info-label">微信号：</span>
                        <div class="detail-value">
                          {{ displayValue(socialInfo.weixin_no) }}
                          <el-button
                            v-if="vk.pubfn.isNotNull(socialInfo.weixin_no)"
                            type="text"
                            class="icon-button copy-button"
                            icon="el-icon-document-copy"
                            title="复制微信号"
                            @click="copyText(socialInfo.weixin_no)"
                          ></el-button>
                        </div>
                      </div>
                    </div>
                  </div>
                  <el-image
                    v-if="vk.pubfn.isNotNull(socialInfo.weixin_qrcode)"
                    class="social-qrcode"
                    :src="socialInfo.weixin_qrcode"
                    fit="contain"
                    alt="微信二维码"
                    :preview-src-list="[socialInfo.weixin_qrcode]"
                  ></el-image>
                  <span v-else class="summary-empty">暂无二维码</span>
                </section>
              </div>
            </div>
          </el-tab-pane>

          <el-tab-pane label="实名认证" name="realname">
            <div class="detail-grid">
              <section class="detail-card full-row detail-card-realname">
                <div class="detail-card-title">实名认证信息</div>
                <div class="detail-info-grid detail-info-grid-3">
                  <div class="detail-info-item">
                    <span class="detail-info-label">认证状态：</span>
                    <span class="detail-info-value">
                      <el-tag :type="realnameStatusInfo.tagType" size="mini" effect="light">{{ realnameStatusInfo.label }}</el-tag>
                    </span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">认证类型：</span>
                    <span class="detail-info-value">{{ realnameTypeText }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">认证时间：</span>
                    <span class="detail-info-value">{{ formatTime(realnameAuth.auth_date) }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">真实姓名/企业名：</span>
                    <span class="detail-info-value">{{ realnameAuth.real_name || '-' }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">证件号码：</span>
                    <span class="detail-info-value">{{ realnameAuth.identity || '-' }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">联系人：</span>
                    <span class="detail-info-value">{{ realnameAuth.contact_person || '-' }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">联系人手机号：</span>
                    <span class="detail-info-value">{{ realnameAuth.contact_mobile || '-' }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">联系人邮箱：</span>
                    <span class="detail-info-value">{{ realnameAuth.contact_email || '-' }}</span>
                  </div>
                </div>
              </section>
            </div>
          </el-tab-pane>

          <el-tab-pane label="注册环境" name="registerEnv">
            <div class="detail-grid">
              <section class="detail-card full-row">
                <div class="detail-card-title">注册环境信息</div>
                <div class="detail-info-grid detail-info-grid-3">
                  <div class="detail-info-item">
                    <span class="detail-info-label">AppId：</span>
                    <span class="detail-info-value">{{ registerEnv.appid || '-' }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">平台：</span>
                    <span class="detail-info-value">{{ registerEnv.uni_platform || '-' }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">系统：</span>
                    <span class="detail-info-value">{{ registerEnv.os_name || '-' }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">应用名称：</span>
                    <span class="detail-info-value">{{ registerEnv.app_name || '-' }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">应用版本：</span>
                    <span class="detail-info-value">{{ registerEnv.app_version || '-' }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">版本号：</span>
                    <span class="detail-info-value">{{ registerEnv.app_version_code || '-' }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">渠道/场景：</span>
                    <span class="detail-info-value">{{ registerEnv.channel || '-' }}</span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">客户端IP：</span>
                    <span class="detail-info-value">{{ registerEnv.client_ip || '-' }}</span>
                  </div>
                </div>
              </section>
            </div>
          </el-tab-pane>

          <el-tab-pane label="角色与权限" name="rolePermission">
            <div class="detail-grid">
              <section class="detail-card">
                <div class="detail-card-title">
                  角色列表
                  <el-button type="text" class="icon-button" icon="el-icon-edit-outline" title="授权角色" @click="onBindRole"></el-button>
                </div>
                <div class="tag-list">
                  <el-tag disable-transitions v-for="item in roleTagList" :key="item.value" size="mini" effect="light" type="primary">{{ item.label }}</el-tag>
                  <span v-if="roleTagList.length === 0" class="summary-empty">暂无角色</span>
                </div>
              </section>
              <section class="detail-card">
                <div class="detail-card-title">权限状态</div>
                <div class="detail-info-grid">
                  <div class="detail-info-item">
                    <span class="detail-info-label">允许登录后台：</span>
                    <span class="detail-info-value">
                      <el-tag :type="detailData.allow_login_background ? 'success' : 'danger'" size="mini" effect="light">
                        {{ detailData.allow_login_background ? '允许' : '禁止' }}
                      </el-tag>
                    </span>
                  </div>
                  <div class="detail-info-item">
                    <span class="detail-info-label">可登录应用：</span>
                    <span class="detail-info-value">{{ appTagList.length > 0 ? appTagList.length + ' 个' : '全部应用' }}</span>
                  </div>
                </div>
              </section>
            </div>
          </el-tab-pane>

          <el-tab-pane label="操作日志" name="logs">
            <div class="detail-grid">
              <section class="detail-card full-row">
                <div class="detail-card-title">用户时间线</div>
                <el-timeline>
                  <el-timeline-item v-for="(item, index) in timelineList" :key="index" :timestamp="item.time" placement="top">
                    <div class="timeline-title">{{ item.title }}</div>
                    <div class="timeline-desc">{{ item.desc }}</div>
                  </el-timeline-item>
                </el-timeline>
              </section>
            </div>
          </el-tab-pane>
        </el-tabs>
      </div>
    </div>

    <template v-slot:footer="{ close }">
      <div class="dialog-footer">
        <el-button @click="close">关闭</el-button>
      </div>
    </template>
  </vk-data-dialog>
</template>

<script>
  let vk = uni.vk;
  export default {
    props: {
      value: {
        type: Object,
        default: function () {
          return {
            show: false,
            item: '',
          };
        },
      },
    },
    data() {
      return {
        page: {
          title: '用户详情',
          width: '1100px',
          loading: false,
        },
        activeTab: 'base',
        detailData: {},
      };
    },
    methods: {
      onOpen() {
        let item = this.value.item || {};
        this.activeTab = 'base';
        this.detailData = vk.pubfn.copyObject(item);
        this.getDetailInfo();
      },
      onClose() {
        this.activeTab = 'base';
        this.detailData = {};
      },
      getDetailInfo() {
        let item = this.value.item || {};
        if (vk.pubfn.isNull(item._id)) {
          return;
        }
        vk.callFunction({
          url: 'admin/system/user/sys/getInfo',
          loading: { that: this, name: 'page.loading' },
          data: {
            _id: item._id,
          },
          success: (data) => {
            this.detailData = Object.assign({}, this.detailData, data.info || {});
          },
        });
      },
      displayValue(value) {
        return vk.pubfn.isNull(value) ? '-' : value;
      },
      formatTime(value) {
        if (vk.pubfn.isNull(value)) {
          return '-';
        }
        return vk.pubfn.timeFormat(value, 'yyyy-MM-dd hh:mm:ss');
      },
      copyText(text) {
        if (vk.pubfn.isNull(text)) {
          return;
        }
        vk.setClipboardData({
          data: String(text),
          success: () => {
            vk.toast('复制成功');
          },
        });
      },
      getObjectValue(obj, path, defaultValue = '-') {
        return vk.pubfn.getData(obj || {}, path, defaultValue);
      },
      onEditUser() {
        this.$emit('edit-user', vk.pubfn.copyObject(this.detailData));
      },
      onEditTags() {
        this.$emit('edit-tags', vk.pubfn.copyObject(this.detailData));
      },
      onEditComment() {
        this.$emit('edit-comment', vk.pubfn.copyObject(this.detailData));
      },
      onResetPassword() {
        this.$emit('reset-password', vk.pubfn.copyObject(this.detailData));
      },
      onBindRole() {
        this.$emit('bind-role', vk.pubfn.copyObject(this.detailData));
      },
      refresh() {
        let { value = {} } = this;
        if (value.show) {
          this.getDetailInfo();
        }
      },
    },
    computed: {
      displayName() {
        return this.detailData.nickname || this.detailData.username || '未命名用户';
      },
      statusInfo() {
        let map = {
          0: { label: '正常', tagType: 'success' },
          1: { label: '冻结', tagType: 'danger' },
          2: { label: '审核中', tagType: 'primary' },
          3: { label: '审核拒绝', tagType: 'info' },
          4: { label: '已注销', tagType: 'warning' },
        };
        // status 不存在或为null都代表正常
        let val = this.detailData.status || 0;
        return map[val] || { label: '未知', tagType: 'info' };
      },
      genderText() {
        let map = {
          0: '保密',
          1: '男',
          2: '女',
        };
        // gender 不存在或为null都代表保密
        let val = this.detailData.gender || 0;
        return map[val] || '保密';
      },
      roleTagList() {
        let roleList = this.detailData.roleList;
        if (Array.isArray(roleList) && roleList.length > 0) {
          return roleList.map((item) => {
            return {
              value: item.role_id,
              label: item.role_name,
            };
          });
        }
        let role = this.detailData.role;
        if (!Array.isArray(role)) {
          return [];
        }
        return role.map((item) => {
          return {
            value: item,
            label: item,
          };
        });
      },
      appTagList() {
        let appList = this.detailData.appList;
        if (Array.isArray(appList) && appList.length > 0) {
          return appList.map((item) => {
            return {
              value: item.appid || item.name,
              label: item.name || item.appid || '-',
            };
          });
        }
        let appidList = this.detailData.dcloud_appid;
        if (!Array.isArray(appidList)) {
          return [];
        }
        return appidList.map((item) => {
          return {
            value: item,
            label: item,
          };
        });
      },
      inviterUserInfo() {
        let inviterUserInfo = this.detailData.inviterUserInfo;
        if (Array.isArray(inviterUserInfo) && inviterUserInfo.length > 0) {
          return inviterUserInfo[0];
        }
        return {};
      },
      inviterName() {
        return this.inviterUserInfo.nickname || this.inviterUserInfo.username || '-';
      },
      inviterId() {
        return this.inviterUserInfo._id || this.getObjectValue(this.detailData, 'inviter_uid[0]', '-');
      },
      inviterLockInfo() {
        if (Number(this.detailData.inviter_lock) === 1) {
          return { label: '已锁定', tagType: 'warning' };
        }
        return { label: '未锁定', tagType: 'info' };
      },
      socialInfo() {
        return this.detailData.social_info || {};
      },
      registerEnv() {
        return this.detailData.register_env || {};
      },
      realnameAuth() {
        return this.detailData.realname_auth || {};
      },
      realnameTypeText() {
        if (Number(this.realnameAuth.type) === 1) {
          return '企业用户';
        }
        if (Number(this.realnameAuth.type) === 0) {
          return '个人用户';
        }
        return '-';
      },
      realnameStatusInfo() {
        let map = {
          0: { label: '未认证', tagType: 'info' },
          1: { label: '等待认证', tagType: 'warning' },
          2: { label: '认证通过', tagType: 'success' },
          3: { label: '认证失败', tagType: 'danger' },
        };
        return map[this.realnameAuth.auth_status] || { label: '未认证', tagType: 'info' };
      },
      thirdPartyRows() {
        const vk = uni.vk;
        let rows = [];
        let pushRow = (key, label, isBound, iconClass, className) => {
          rows.push({
            key,
            label,
            isBound,
            iconClass,
            className,
          });
        };
        let hasValue = (value) => vk.pubfn.isNotNull(value);
        let hasObjectValue = (obj) => {
          if (vk.pubfn.isNull(obj) || typeof obj !== 'object') {
            return false;
          }
          return Object.keys(obj).some((key) => {
            return vk.pubfn.isNotNull(obj[key]);
          });
        };
        let wxOpenid = this.detailData.wx_openid || {};
        let wxBound = [wxOpenid.app, wxOpenid['app-plus'], wxOpenid['mp-weixin'], wxOpenid['h5-weixin'], wxOpenid['web-weixin'], wxOpenid.h5, wxOpenid.web].some((item) =>
          hasValue(item)
        );
        pushRow('wechat', '微信', wxBound, 'vk-icon-weixin', 'platform-wechat');
        pushRow('alipay', '支付宝', hasValue(this.detailData.ali_openid), 'vk-icon-zhifubaozhifu', 'platform-alipay');
        pushRow('douyin', '抖音', hasObjectValue(this.detailData.douyin_openid), 'vk-icon-douyin', 'platform-douyin');
        pushRow('huawei', '华为', hasObjectValue(this.detailData.huawei_openid), 'vk-icon-huawei', 'platform-huawei');
        pushRow('apple', '苹果', hasValue(this.detailData.apple_openid), 'vk-icon-apple', 'platform-apple');
        let qqOpenid = this.detailData.qq_openid;
        let qqBound = typeof qqOpenid === 'object' ? hasObjectValue(qqOpenid) : hasValue(qqOpenid);
        pushRow('qq', 'QQ', qqBound, 'vk-icon-QQ', 'platform-qq');
        return rows;
      },
      userTagList() {
        let list = this.detailData.tagList;
        if (!Array.isArray(list)) {
          return [];
        }
        return list.map((item) => {
          return item.name;
        });
      },
      timelineList() {
        const vk = uni.vk;
        let list = [];
        list.push({
          title: '用户注册',
          time: this.formatTime(this.detailData.register_date),
          desc: '注册IP：' + (this.detailData.register_ip || '-'),
        });
        if (vk.pubfn.isNotNull(this.detailData.last_login_date)) {
          list.push({
            title: '最后登录',
            time: this.formatTime(this.detailData.last_login_date),
            desc: '登录IP：' + (this.detailData.last_login_ip || '-'),
          });
        }
        if (vk.pubfn.isNotNull(this.detailData.invite_time)) {
          list.push({
            title: '建立邀请关系',
            time: this.formatTime(this.detailData.invite_time),
            desc: '邀请人：' + this.inviterName,
          });
        }
        if (vk.pubfn.isNotNull(this.getObjectValue(this.detailData, 'close_account.apply_time', ''))) {
          list.push({
            title: '申请注销',
            time: this.formatTime(this.getObjectValue(this.detailData, 'close_account.apply_time', '')),
            desc: '状态：' + this.statusInfo.label,
          });
        }
        return list;
      },
    },
  };
</script>

<style lang="scss" scoped>
  ::v-deep .el-dialog.vk-user-detail-dialog {
    &:not(.is-fullscreen) {
      display: flex;
      flex-direction: column;
      max-width: calc(100% - 32px);
      max-height: 92vh;
    }

    > .el-dialog__body {
      min-height: 0;
      overflow-y: auto;
      padding: 0;
    }

    > .el-dialog__footer {
      position: static;
      padding: 10px 24px;
    }
  }

  .detail-panel {
    --section-gap: 20px;
    --row-height: 35px;
    --title-gap: 12px;
    padding: 0 28px;
    color: #303133;
    font-size: 14px;
    line-height: 22px;
    word-break: normal;
    overflow-wrap: anywhere;
  }

  .profile-header,
  .profile-user,
  .profile-title,
  .profile-meta,
  .profile-field,
  .detail-value,
  .profile-actions,
  .tag-list {
    display: flex;
    align-items: center;
    min-width: 0;
  }

  .profile-header {
    justify-content: space-between;
    gap: 16px;
    padding: 24px 0 12px;
  }

  .profile-user {
    gap: 18px;
  }

  .profile-avatar {
    flex: none;
    background-color: #f0f2f5;
    color: #c0c4cc;
    font-size: 30px;
  }

  .profile-content {
    min-width: 0;
  }

  .profile-title,
  .profile-meta,
  .tag-list {
    flex-wrap: wrap;
    gap: 8px;
  }

  .profile-title {
    gap: 10px;
  }

  .profile-name {
    font-size: 22px;
    font-weight: 600;
    line-height: 28px;
  }

  .profile-roles {
    border-left: 1px solid #dcdfe6;
    padding-left: 12px;
    margin-left: 2px;
  }

  .profile-meta {
    margin-top: 8px;
    gap: 3px 24px;
    font-size: 13px;
    color: #606266;
  }

  .profile-field .detail-info-label {
    flex: none;
  }

  .profile-actions {
    flex: none;
  }

  .detail-tabs ::v-deep {
    .el-tabs__header {
      margin: 0;
    }

    .el-tabs__nav-wrap::after {
      height: 1px;
      background-color: #e4e7ed;
    }

    .el-tabs__item,
    .el-tabs__nav-next,
    .el-tabs__nav-prev {
      height: 46px;
      line-height: 46px;
    }

    .el-tabs__item.is-active {
      font-weight: 600;
    }

    .el-tabs__content {
      padding: 24px 0;
    }
  }

  .detail-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(326px, 33%);
    gap: 32px;
  }

  .detail-main,
  .detail-aside,
  .detail-card {
    min-width: 0;
  }

  .detail-aside {
    padding-left: 32px;
    border-left: 1px solid #ebeef5;
  }

  .detail-main .detail-card + .detail-card,
  .detail-aside .detail-card + .detail-card {
    padding-top: var(--section-gap);
    margin-top: var(--section-gap);
    border-top: 1px solid #ebeef5;
  }

  .detail-card-title {
    font-size: 15px;
    font-weight: 600;
    line-height: 16px;
    padding-left: 10px;
    border-left: 3px solid #409eff;
    margin-bottom: var(--title-gap);
  }

  .detail-info-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    column-gap: 20px;
  }

  .detail-main .detail-info-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .detail-info-grid-3 {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .full-row {
    grid-column: 1 / -1;
  }

  .detail-info-item,
  .third-party-item {
    display: flex;
    align-items: center;
    min-height: var(--row-height);
  }

  .detail-info-label {
    flex: 0 0 98px;
    color: #727883;
  }

  .detail-info-grid-3 .detail-info-label {
    flex-basis: 116px;
  }

  .detail-info-value {
    min-width: 0;
  }

  .detail-value {
    column-gap: 4px;
  }

  .icon-button {
    flex: none;
    color: #909399;
    font-size: 14px;
    padding: 3px;
    vertical-align: middle;
    &:hover,
    &:focus {
      color: #409eff;
    }
  }

  .copy-button {
    // 复制图标字形偏高 1px，调整上下内边距，保持按钮总高度不变。
    padding: 4px 3px 2px;
    opacity: 0;
    pointer-events: none;
  }

  .profile-field:hover .copy-button,
  .detail-info-item:hover .copy-button,
  .copy-button:focus-visible {
    opacity: 1;
    pointer-events: auto;
  }

  .tag-list .el-tag {
    height: auto;
    max-width: 100%;
    white-space: normal;
  }

  .summary-empty {
    color: #909399;
    font-size: 13px;
  }

  .third-party-item {
    gap: 12px;
    min-height: 36px;
  }

  @media screen and (min-width: 991px) {
    .detail-aside,
    .detail-aside > .detail-card:first-child {
      display: flex;
      flex-direction: column;
    }

    .detail-aside > .detail-card:first-child,
    .third-party-list {
      flex: 1;
    }

    .third-party-list {
      display: grid;
      grid-auto-rows: 1fr;
    }

    // 社交信息与左侧三行邀请信息的标题对齐
    .social-info .detail-info-item {
      min-height: calc(var(--row-height) * 1.5);
    }
  }

  .platform-label {
    flex: 1;
  }

  .account-bound {
    color: #529b2e;
    font-size: 13px;
  }

  .platform-wechat {
    color: #1aad19;
  }

  .platform-alipay {
    color: #1677ff;
  }

  .platform-apple,
  .platform-douyin {
    color: #111111;
  }

  .platform-qq {
    color: #12b7f5;
  }

  .platform-huawei {
    color: #d81e06;
  }

  .detail-card-social {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px;

    .detail-info-label {
      flex-basis: 64px;
    }
  }

  .social-info {
    flex: 1 0 184px;
    min-width: 0;
  }

  .social-qrcode {
    flex: none;
    width: 88px;
    height: 88px;
    padding: 4px;
    border-radius: 4px;
    border: 1px solid #ebeef5;
  }

  .timeline-title {
    font-weight: 600;
  }

  .timeline-desc {
    margin-top: 4px;
    color: #606266;
    font-size: 13px;
  }

  .dialog-footer {
    display: flex;
    justify-content: flex-end;
    .el-button {
      min-width: 76px;
    }
  }

  @media screen and (max-height: 840px) {
    .detail-panel {
      --section-gap: 14px;
      --row-height: 31px;
      --title-gap: 8px;
    }
    .profile-header {
      padding: 16px 0 6px;
    }
    .detail-tabs ::v-deep .el-tabs__content {
      padding: 18px 0;
    }
  }

  @media screen and (max-width: 1099px) {
    .detail-panel {
      padding: 0 20px;
    }
    .detail-grid {
      gap: 20px;
      grid-template-columns: minmax(0, 1fr) 314px;
    }
    .detail-aside {
      padding-left: 20px;
    }
    .detail-info-label {
      flex-basis: 92px;
    }
    .detail-card-basic .detail-info-label {
      flex-basis: 78px;
    }
    .detail-info-grid-3 {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  @media screen and (max-width: 990px) {
    .detail-grid {
      grid-template-columns: minmax(0, 1fr);
    }
    .detail-aside {
      border-left: none;
      padding: var(--section-gap) 0 0;
      border-top: 1px solid #ebeef5;
    }
    .third-party-list {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 0 32px;
    }
  }

  @media screen and (max-width: 760px) {
    .profile-header {
      align-items: flex-start;
      flex-direction: column;
    }

    .profile-user {
      align-items: flex-start;
      gap: 12px;
    }

    .profile-avatar {
      max-width: 52px;
      max-height: 52px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .profile-actions {
      flex-wrap: wrap;
      gap: 8px;
      .el-button {
        margin-left: 0;
      }
    }

    .profile-roles {
      border-left: none;
      padding-left: 0;
      margin-left: 0;
    }

    .detail-main .detail-info-grid,
    .detail-info-grid-3,
    .third-party-list {
      grid-template-columns: minmax(0, 1fr);
    }
  }
</style>
