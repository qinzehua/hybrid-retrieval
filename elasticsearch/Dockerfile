# 官方 ES 基础镜像
FROM elastic/elasticsearch:9.4.4

# 安装 IK 分词（版本必须与 ES 一致）
RUN elasticsearch-plugin install --batch \
  https://release.infinilabs.com/analysis-ik/stable/elasticsearch-analysis-ik-9.4.4.zip
