
`
`class GoogleFilterWizard(models.TransientModel):
    _name = 'shopify.gf.google.filter.wizard'
    _description = 'Google filter wizard'

    metric_id = fields.Many2one('shopify.gf.metric', domain="[('id', 'in', context['default_metric_idf'])]")
    metric_value_id = fields.Many2one('shopify.gf.metric.value',
                                      domain="[('id', 'in', context['default_metric_value_idf'])]")

    @api.onchange('metric_id')
    def action_select_value(self):
        x = self.metric_id.id
        if self.metric_id:
            metric_value_ids = self.env['shopify.gf.metric.value'].search([('metric_id', '=', x)])

            default_ids = []
            for record in metric_value_ids:
                default_ids.append(record.id)

            context = dict(self.env.context)
            context.update({'default_metric_value_idf': default_ids})
            self.env.context = context

            self.metric_value_id = default_ids[0]

            action = {
                'type': 'ir.actions.act_window',
                'view_mode': 'form',
                'res_model': 'shopify.gf.google.filter.wizard',
                'views': [[False, 'form']],
                'target': 'current',
                'context': {'default_metric_value_idf': default_ids, 'default_metric_idf': x}
            }
            action['domain'] = {'metric_value_id': [('id', 'in', default_ids)]}

            return action


    @api.model
    def action_google_filter(self, *args, **kwargs):
        shop_id = 4

        # self.env['shopify.gif.metric'].search([('value_ids' , '>' , '0')])
        # .search('values_id' > 0)
        # value_ids
        # metric-d
        # shopify_gf_metric_value.id,
        # shopify_gf_metric_value.name
        self._cr.execute("""
                        SELECT
                            DISTINCT shopify_gf_metric.name,
                            shopify_gf_metric.id
                        FROM shopify_gf_metric_value_shopify_gf_product_rel
                            INNER JOIN shopify_gf_product  ON (shopify_gf_metric_value_shopify_gf_product_rel.shopify_gf_product_id = shopify_gf_product.id)
                            INNER JOIN shopify_gf_metric_value ON (shopify_gf_metric_value_shopify_gf_product_rel.shopify_gf_metric_value_id = shopify_gf_metric_value.id)
                            INNER JOIN shopify_gf_metric ON(shopify_gf_metric_value.metric_id =shopify_gf_metric.id )
                        WHERE
                            (shopify_gf_product.shop_id =%s) 
                        ORDER BY shopify_gf_metric.id    
                    """, (shop_id,))

        savedFilter = self._cr.fetchall()
        metric_ids = []
        if savedFilter:
            for item in savedFilter:
                name = item[0]
                id = item[1]
                metric_ids.append(id)

        action = {
            'type': 'ir.actions.act_window',
            'view_mode': 'form',
            'res_model': 'shopify.gf.google.filter.wizard',
            'views': [[False, 'form']],
            'target': 'new',
            'context': {'default_metric_idf': metric_ids}
        }
        # action['domain'] = {'metric_id': [('metric_id', 'in', metric_ids)]}
        action['domain'] = [('metric_id', 'in', metric_ids)]

        return action
`