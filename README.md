tables under drdo_db
-- ----------------------------
-- Table structure for `groups`
-- ----------------------------
CREATE TABLE `groups` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `group_name` varchar(100) NOT NULL,
  `group_template` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_bin DEFAULT NULL CHECK (json_valid(`group_template`)),
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

-- ----------------------------
-- Table structure for `users`
-- ----------------------------
CREATE TABLE `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(100) NOT NULL,
  `email` varchar(100) NOT NULL,
  `password` varchar(255) NOT NULL,
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  UNIQUE KEY `email` (`email`)
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

-- ----------------------------
-- Table structure for `forms`
-- ----------------------------
CREATE TABLE `forms` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `group_id` int(11) DEFAULT NULL,
  `form_name` varchar(100) NOT NULL,
  `form_template` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_bin DEFAULT NULL CHECK (json_valid(`form_template`)),
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  `pages` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL DEFAULT json_array() CHECK (json_valid(`pages`)),
  PRIMARY KEY (`id`),
  KEY `group_id` (`group_id`),
  CONSTRAINT `forms_ibfk_1` FOREIGN KEY (`group_id`) REFERENCES `groups` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=15 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

-- ----------------------------
-- Table structure for `form_submissions`
-- ----------------------------
CREATE TABLE `form_submissions` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `form_id` int(11) DEFAULT NULL,
  `user_id` int(11) DEFAULT NULL,
  `submission_data` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_bin DEFAULT NULL CHECK (json_valid(`submission_data`)),
  `submitted_at` timestamp NOT NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  KEY `form_id` (`form_id`),
  KEY `user_id` (`user_id`),
  CONSTRAINT `form_submissions_ibfk_1` FOREIGN KEY (`form_id`) REFERENCES `forms` (`id`) ON DELETE CASCADE,
  CONSTRAINT `form_submissions_ibfk_2` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=21 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;


.................................

mmg add 
[
  {
    "group_id": 1,
    "form_name": "Indent Check List – GH/AD & User (Full)",
    "form_template": {
      "header": "Indent Check List – GH/AD & User"
    },
    "pages": [
      {
        "title": "Indent Check List – GH/AD (MMG1)",
        "fields": [
          {"name": "copy_of_demand", "type": "checkbox", "label": "Copy of demand as per format DRDO.DM.01 with SoC"},
          {"name": "checklist_signed_director", "type": "checkbox", "label": "Check-list signed/countersigned by the Director/Program Director as per Part II of DRDO.DM.01"},
          {"name": "copy_of_draft_rfp", "type": "checkbox", "label": "Copy of Draft RFP or all relevant details as per DRDO.BM.02"},
          {"name": "copy_of_pac", "type": "checkbox", "label": "Copy of PAC as per format DRDO.DM.02, if applicable"},
          {"name": "detailed_justification_bidding", "type": "checkbox", "label": "Copy of detailed justification for procurement through single bidding mode as per format DRDO.DM.03, if applicable"},
          {"name": "questionnaire_capital_procurement", "type": "checkbox", "label": "Duly filled-in questionnaire for acceptance of necessity in case of Capital procurement as per format DRDO.DM.04, where applicable"},
          {"name": "vendor_list", "type": "checkbox", "label": "List of vendors with vendor registration/enlistment No. and basis of selection of vendors (for Limited Bidding Mode (LBM)/Single Bidding Mode (SBM) only)"},
          {"name": "eoi_rfi_report", "type": "checkbox", "label": "EOI/RFI report, if applicable"},
          {"name": "free_issue_material", "type": "checkbox", "label": "Scope of Free Issue Material (FIM)"},
          {"name": "justification_for_waiver", "type": "checkbox", "label": "Justification for waiver of e-publishing, e-procurement and any other terms and conditions, if required"}
        ]
      },
      {
        "title": "Indent Check List – User (for Estimated Cost > Rs. 25,000/-) (MMG2)",
        "fields": [
          {"name": "soc_justification", "type": "textarea", "label": "Statement of Case (SoC)/ Justification is enclosed with demand form with following"},
          {"name": "justification_requirement_quantity", "type": "textarea", "label": "a) Justification for the requirement and quantity"},
          {"name": "justification_bidding_mode", "type": "textarea", "label": "b) Justification for the proposed mode of bidding (if not an open bidding)"},
          {"name": "existing_holder", "type": "text", "label": "c) Existing Holder, if any"},
          {"name": "cost_of_item", "type": "number", "label": "d) Cost of the item"},
          {"name": "budget_head", "type": "text", "label": "e) Budget Head"},
          {"name": "self_certificate", "type": "checkbox", "label": "f) Self Certificate (mentioning that the specifications are generic except for PAC or ST)"},
          {"name": "specifications", "type": "textarea", "label": "Specifications"},
          {"name": "delivery_period", "type": "text", "label": "Delivery Period, Warranty, AMC, CAMC (if required)"},
          {"name": "delivery_location", "type": "text", "label": "Delivery Location"},
          {"name": "list_of_deliverables", "type": "textarea", "label": "List of Deliverables"},
          {"name": "inspection_procedure", "type": "text", "label": "Inspection/Acceptance Test Procedure"},
          {"name": "vendor_qualification_criteria", "type": "textarea", "label": "Vendor Qualification Criteria (VQC), if any"},
          {"name": "scope_period_of_work", "type": "textarea", "label": "Scope and period of work (in case of procurement of services)"},
          {"name": "cost_proposal_budget", "type": "number", "label": "Cost of the proposal/ Budgetary Estimate"},
          {"name": "mode_of_bidding", "type": "text", "label": "Mode of Bidding/ Repeat Order: LT/OT/Single Tender/PBM/SWOD"},
          {"name": "proprietary_article_certificate", "type": "checkbox", "label": "Proprietary Article Certificate (PAC) as per format at DRDO.DM.02 for proprietary items"},
          {"name": "justification_pac", "type": "textarea", "label": "Justification for PAC"},
          {"name": "justification_sbm", "type": "textarea", "label": "Justification for procurement on Single Bidding Mode (SBM) as per DRDO.DM.03"},
          {"name": "single_source_certificate", "type": "checkbox", "label": "Single Source Certificate DM.03"},
          {"name": "insurance_cover_requirement", "type": "checkbox", "label": "Requirement of insurance cover"},
          {"name": "fbe_reference", "type": "text", "label": "Reference of projected demand in the Forecast Budget Estimate (FBE) (Else reasons for non-reflection in FBE justification)"},
          {"name": "fim_if_any", "type": "checkbox", "label": "Free Issue Material, if any"},
          {"name": "gem_availability_user", "type": "checkbox", "label": "GeM Availability Certificate - User"},
          {"name": "final_all_docs_signed", "type": "checkbox", "label": "All Documents to be Signed & Countersigned by User & AD"}
        ]
      },
      {
        "title": "Indent Check List – GH/AD (for Estimated Cost > Rs. 25,000/-) (MMG3)",
        "fields": [
          {"name": "existing_holding_utilization", "type": "textarea", "label": "Existing holding of indented stores vis-à-vis consumption pattern or proposed utilization"},
          {"name": "necessity_confirmation", "type": "checkbox", "label": "Confirm that the necessity is absolute and there is no duplication"},
          {"name": "check_splitting_of_demand", "type": "checkbox", "label": "Check against splitting of demand to avoid approval of higher CFAs"},
          {"name": "specification_generic", "type": "textarea", "label": "Confirmation that the specifications mentioned are generic and do not contain any brand name/part/model number except by way of indication of comparable quality"},
          {"name": "findings_board_on_bidding", "type": "textarea", "label": "Recommend mode of bidding with justification and comment on reasons given by indentor for choosing Single/Limited/PAC/Repeat/RC/SWOD mode of bidding; also justification for choosing unregistered vendor or need for pre-bid conference, if required"},
          {"name": "approved_annual_plan", "type": "checkbox", "label": "Confirm that proposed procurement is part of an approved annual build/up project procurement plan"},
          {"name": "ascertain_additional_expenditure", "type": "textarea", "label": "Ascertain whether procurement requires other complementary/supplementary expenditure such as software, Civil works, etc. Provide details"},
          {"name": "mmg_realistic_time", "type": "text", "label": "Specify a realistic time for MMG to process the approved demand"},
          {"name": "justification_for_waivers", "type": "textarea", "label": "Comment on justifications given for dispensation from e-publishing and other waivers, if requested"},
          {"name": "eligibility_criteria_bidders", "type": "textarea", "label": "Comment on eligibility criteria for bidders as per Public Procurement (Preference to Make in India), Order-2017 as amended"},
          {"name": "proposed_vqc_terms", "type": "textarea", "label": "Comment on proposed VQC and special terms and conditions"},
          {"name": "growth_of_work_applicability", "type": "checkbox", "label": "Comment on applicability of 'Growth of Work' (if any)"},
          {"name": "expenditure_sanction_requirement", "type": "textarea", "label": "Comment on the requirement of Expenditure Sanction along with demand approval"},
          {"name": "gem_availability_report", "type": "checkbox", "label": "Confirm GeM Availability Report"},
          {"name": "confirm_user_ad_signature", "type": "checkbox", "label": "Confirm User & AD Signature on all documents as per 'Indent Checklist' - User"}
        ]
      },
      {
        "title": "Role and Responsibilities of Lab (MMG4)",
        "fields": [
          {"name": "central_stock_endorsement", "type": "checkbox", "label": "Non-availability endorsement for centrally stocked items. (Not required for service/maintenance contracts)"},
          {"name": "purchase_policy_covered", "type": "checkbox", "label": "Stores are covered under purchase/price preference/product reservation policy by Government/DRDO."},
          {"name": "avoid_demand_split", "type": "checkbox", "label": "That demand has not been split to avoid sanction of higher CFA."},
          {"name": "scrutinize_special_terms", "type": "textarea", "label": "Scrutinize the special terms and conditions in RFP."},
          {"name": "eligibility_criteria", "type": "textarea", "label": "Eligibility criteria for bidders as per procurement policy."},
          {"name": "explore_bulk_purchase", "type": "checkbox", "label": "Explore possibility of bulk purchase of common equipment/spares."},
          {"name": "endorse_previous_procurements", "type": "textarea", "label": "Endorse details of previous procurements, if any (last three years)."},
          {"name": "gst_exemption", "type": "checkbox", "label": "Check applicability of GST/Custom Duty Exemption"},
          {"name": "record_expenditure", "type": "textarea", "label": "Record consolidated values of expenditure, commitments entered, and cases in pipeline."},
          {"name": "fund_availability", "type": "checkbox", "label": "Ensure availability of funds in relevant budget head."},
          {"name": "fix_emd", "type": "number", "label": "Fix an amount for EMD (2% to 5% of estimated cost)."},
          {"name": "fix_security_bond", "type": "number", "label": "Fix percentage for Performance Security Bond as per norms."},
          {"name": "scrutinize_cost_estimate", "type": "number", "label": "Scrutinize the estimated cost of the proposal."},
          {"name": "growth_of_work_requirement", "type": "checkbox", "label": "Scrutinize the requirement of 'Growth of Work', if proposed."},
          {"name": "expenditure_sanction_recommend", "type": "textarea", "label": "Recommend the requirement of Expenditure Sanction on cost not exceeding basis, subject to compliance with RFP and demand approval."},
          {"name": "cnc_requirement", "type": "checkbox", "label": "Check whether CNC is required to be convened for COTS items/services, and ensure compliance per approval time."}
        ]
      }
    ]
  }
]

mmg submit
{
  "form_id": 1,
  "user_id": 1,
  "submission_data": {
    "copy_of_demand": true,
    "checklist_signed_director": true,
    "copy_of_draft_rfp": false,
    "copy_of_pac": true,
    "detailed_justification_bidding": false,
    "questionnaire_capital_procurement": true,
    "vendor_list": false,
    "eoi_rfi_report": true,
    "free_issue_material": false,
    "justification_for_waiver": true,
    "soc_justification": "Procurement needed for XYZ equipment.",
    "justification_requirement_quantity": "Required for new lab setup.",
    "justification_bidding_mode": "Single bidding justified by urgency.",
    "existing_holder": "",
    "cost_of_item": 500000,
    "budget_head": "R&D Equipments",
    "self_certificate": true,
    "specifications": "All items must meet DRDO specifications.",
    "delivery_period": "45 days",
    "delivery_location": "Main DRDO Store",
    "list_of_deliverables": "Item + user manual + warranty card.",
    "inspection_procedure": "QA team inspection upon delivery.",
    "vendor_qualification_criteria": "",
    "scope_period_of_work": "",
    "cost_proposal_budget": 500000,
    "mode_of_bidding": "Single",
    "proprietary_article_certificate": false,
    "justification_pac": "",
    "justification_sbm": "Urgency justifies SBM.",
    "single_source_certificate": false,
    "insurance_cover_requirement": true,
    "fbe_reference": "Included in FBE Jan 2025.",
    "fim_if_any": false,
    "gem_availability_user": true,
    "final_all_docs_signed": true,
    "existing_holding_utilization": "",
    "necessity_confirmation": true,
    "check_splitting_of_demand": false,
    "specification_generic": "Generic specs except for special connectors.",
    "findings_board_on_bidding": "RC not available, hence Single.",
    "approved_annual_plan": true,
    "ascertain_additional_expenditure": "",
    "mmg_realistic_time": "60 days",
    "justification_for_waivers": "",
    "eligibility_criteria_bidders": "",
    "proposed_vqc_terms": "",
    "growth_of_work_applicability": false,
    "expenditure_sanction_requirement": "As per authority.",
    "gem_availability_report": true,
    "confirm_user_ad_signature": true,
    "central_stock_endorsement": false,
    "purchase_policy_covered": true,
    "avoid_demand_split": true,
    "scrutinize_special_terms": "",
    "eligibility_criteria": "",
    "explore_bulk_purchase": false,
    "endorse_previous_procurements": "No recent purchases.",
    "gst_exemption": true,
    "record_expenditure": "",
    "fund_availability": true,
    "fix_emd": 10000,
    "fix_security_bond": 5,
    "scrutinize_cost_estimate": 500000,
    "growth_of_work_requirement": false,
    "expenditure_sanction_recommend": "",
    "cnc_requirement": false
  }
}


..........
qrsit add
[
  {
    "group_id": 2,
    "form_name": "DRONA Connectivity Form",
    "form_template": {
      "header": "DRONA Connectivity Form",
      "styles": {
        "font_family": "Arial, sans-serif",
        "font_size": "13px",
        "header_align": "center",
        "table_spacing": "20px",
        "field_label_width": "38%",
        "field_value_width": "62%",
        "padding": "8px 5px",
        "label_font_weight": "normal",
        "label_letter_spacing": "1px",
        "value_border_bottom": "1px dotted #222",
        "agreement_ul_margin": "8px 0 8px 40px",
        "agreement_font_style": "italic",
        "section_title_margin": "18px 0 8px 0",
        "signature_block_padding_bottom": "18px"
      }
    },
    "pages": [
      {
        "title": "DRONA Connectivity Form",
        "page_style": {
          "margin_top": "10px",
          "margin_bottom": "10px"
        },
        "fields": [
          {
            "name": "name_of_user",
            "type": "text",
            "label": "Name of user",
            "style": {
              "border_bottom": "1px dotted #222",
              "min_width": "200px",
              "padding_bottom": "4px"
            }
          },
          {
            "name": "designation",
            "type": "text",
            "label": "Designation",
            "style": {
              "border_bottom": "1px dotted #222",
              "min_width": "200px",
              "padding_bottom": "4px"
            }
          },
          {
            "name": "group",
            "type": "text",
            "label": "Group",
            "style": {
              "border_bottom": "1px dotted #222",
              "min_width": "200px",
              "padding_bottom": "4px"
            }
          },
          {
            "name": "room_and_intercom_no",
            "type": "text",
            "label": "Room no. & Intercom No.",
            "style": {
              "border_bottom": "1px dotted #222",
              "min_width": "200px",
              "padding_bottom": "4px"
            }
          },
          {
            "name": "system_make_model_serial_no",
            "type": "text",
            "label": "System Make, Model & Serial No.",
            "style": {
              "border_bottom": "1px dotted #222",
              "min_width": "200px",
              "padding_bottom": "4px"
            }
          },
          {
            "name": "mac_id",
            "type": "text",
            "label": "MAC ID",
            "style": {
              "border_bottom": "1px dotted #222",
              "min_width": "200px",
              "padding_bottom": "4px"
            }
          },

          {
            "name": "agree_a",
            "type": "checkbox",
            "label": "I understand that the system, on which DRONA facility is to be availed, will be used exclusively for office work. In any circumstances, this will not be connected to Internet or any other Intranet.",
            "style": {
              "margin_left": "24px",
              "font_style": "italic"
            }
          },
          {
            "name": "agree_b",
            "type": "checkbox",
            "label": "I will not install pirated software, any irrelevant media files and games on my computer.",
            "style": {
              "margin_left": "24px",
              "font_style": "italic"
            }
          },
          {
            "name": "agree_c",
            "type": "checkbox",
            "label": "Only authorized storage media devices will be connected to the system.",
            "style": {
              "margin_left": "24px",
              "font_style": "italic"
            }
          },
          {
            "name": "agree_d",
            "type": "checkbox",
            "label": "I will not disconnect my DRONA System from network. If any circumstances occurred, I will inform IT department.",
            "style": {
              "margin_left": "24px",
              "font_style": "italic"
            }
          },
          {
            "name": "agree_e",
            "type": "checkbox",
            "label": "I will not format my DRONA System. If any circumstances occurred, I will inform IT department.",
            "style": {
              "margin_left": "24px",
              "font_style": "italic"
            }
          },
          {
            "name": "agree_f",
            "type": "checkbox",
            "label": "In case any suspicious activity observed, I will immediately report it to the DRONA System Administrator (DSA) /Information Security Officer (ISO) of the laboratory for further necessary action.",
            "style": {
              "margin_left": "24px",
              "font_style": "italic"
            }
          },
          {
            "name": "agree_g",
            "type": "checkbox",
            "label": "I will follow DRDO Information Security rules, policy, procedure and guidelines.",
            "style": {
              "margin_left": "24px",
              "font_style": "italic"
            }
          },
          {
            "name": "agree_h",
            "type": "checkbox",
            "label": "I understand that organisation may put additional condition from time to time and I agree to abide these as and when asked.",
            "style": {
              "margin_left": "24px",
              "font_style": "italic"
            }
          },

          {
            "name": "user_sign_date",
            "type": "text",
            "label": "(User sign. with date)",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "150px",
              "padding_bottom": "4px",
              "margin_top": "28px"
            }
          },
          {
            "name": "user_name",
            "type": "text",
            "label": "Name",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "140px",
              "padding_bottom": "4px"
            }
          },
          {
            "name": "user_designation",
            "type": "text",
            "label": "Designation",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "140px",
              "padding_bottom": "4px"
            }
          },

          {
            "name": "ad_gh_name",
            "type": "text",
            "label": "Name",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "140px",
              "padding_bottom": "4px",
              "margin_top": "16px"
            }
          },
          {
            "name": "ad_gh_designation",
            "type": "text",
            "label": "Designation",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "140px",
              "padding_bottom": "4px"
            }
          },

          {
            "name": "ip_address",
            "type": "text",
            "label": "IP Address",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "180px",
              "padding_bottom": "4px",
              "margin_top": "18px"
            }
          },
          {
            "name": "new_patch_cord_issued",
            "type": "checkbox",
            "label": "New patch cord issued (Yes / No)",
            "style": {
              "font_weight": "bold"
            }
          },
          {
            "name": "remarks",
            "type": "textarea",
            "label": "Remarks if any",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "180px",
              "padding_bottom": "4px"
            }
          },
          {
            "name": "dp_port_no",
            "type": "text",
            "label": "DP Port No.",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "150px",
              "padding_bottom": "4px"
            }
          },

          {
            "name": "sign_dsa_name",
            "type": "text",
            "label": "Sign. (DSA) Name",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "130px",
              "padding_bottom": "4px"
            }
          },
          {
            "name": "sign_dsa_designation",
            "type": "text",
            "label": "Designation",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "100px",
              "padding_bottom": "4px"
            }
          },

          {
            "name": "sign_iso_name",
            "type": "text",
            "label": "Sign. (ISO) Name",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "130px",
              "padding_bottom": "4px"
            }
          },
          {
            "name": "sign_iso_designation",
            "type": "text",
            "label": "Designation",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "100px",
              "padding_bottom": "4px"
            }
          },

          {
            "name": "ad_gh_qrsit_name",
            "type": "text",
            "label": "AD / GH QRS&IT Name",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "130px",
              "padding_bottom": "4px",
              "margin_top": "16px"
            }
          },
          {
            "name": "ad_gh_qrsit_designation",
            "type": "text",
            "label": "Designation",
            "style": {
              "border_bottom": "1px dotted #222",
              "width": "100px",
              "padding_bottom": "4px"
            }
          }
        ]
      }
    ]
  }
]

qrsit submit
{
  "form_id": 2,
  "user_id": 1,
  "submission_data": {
    "name_of_user": "Anil Sharma",
    "designation": "IT Specialist",
    "group": "QRS & IT",
    "room_and_intercom_no": "102 / 2145",
    "system_make_model_serial_no": "HP EliteDesk 800 G6 / SN987654",
    "mac_id": "AB:CD:EF:12:34:56",

    "agree_a": true,
    "agree_b": true,
    "agree_c": true,
    "agree_d": true,
    "agree_e": false,
    "agree_f": false,
    "agree_g": true,
    "agree_h": true,

    "user_sign_date": "2025-09-21",
    "user_name": "Anil Sharma",
    "user_designation": "IT Specialist",

    "ad_gh_name": "Pooja Patel",
    "ad_gh_designation": "Head QRS & IT",

    "ip_address": "10.0.0.101",
    "new_patch_cord_issued": true,
    "remarks": "Device setup complete, no issues.",
    "dp_port_no": "DP05",

    "sign_dsa_name": "Rajiv Kumar",
    "sign_dsa_designation": "DSA Officer",

    "sign_iso_name": "Sunita Joshi",
    "sign_iso_designation": "ISO Officer",

    "ad_gh_qrsit_name": "Pooja Patel",
    "ad_gh_qrsit_designation": "QRS & IT Head"
  }
}

...................

admin add
[
  {
    "group_id": 3,
    "form_name": "Leave Application (CFES)",
    "form_template": {
      "header": "Application for Casual/Restricted/Earned/Commuted or Compensatory Leave",
      "subheader": "CENTRE FOR FIRE, EXPLOSIVE & ENVIRONMENT SAFETY (CFES) BRIG. S.K MAZUMDAR MARG, TIMARPUR, DELHI-110054",
      "styles": {
        "font_family": "Arial, sans-serif",
        "font_size": "13px",
        "header_align": "center",
        "table_spacing": "18px",
        "label_width": "42%",
        "value_width": "58%",
        "border_none": "true",
        "label_padding": "8px 4px",
        "value_border_bottom": "1px dotted #222",
        "field_margin_bottom": "12px",
        "section_title_margin": "20px 0 8px 0"
      }
    },
    "pages": [
      {
        "title": "Leave Application Form",
        "fields": [
          {
            "name": "type_of_leave",
            "type": "text",
            "label": "Type of leave / अवकाश का प्रकार",
            "style": { "border_bottom": "1px dotted #222", "width": "220px", "padding_bottom": "4px" }
          },
          {
            "name": "name_of_applicant",
            "type": "text",
            "label": "Name of the applicant / आवेदक का नाम",
            "style": { "border_bottom": "1px dotted #222", "width": "220px", "padding_bottom": "4px" }
          },
          {
            "name": "designation",
            "type": "text",
            "label": "Designation / पदनाम",
            "style": { "border_bottom": "1px dotted #222", "width": "220px", "padding_bottom": "4px" }
          },
          {
            "name": "dept_office_section",
            "type": "text",
            "label": "Dept/Office/Section / विभाग/कार्यालय/अनुभाग",
            "style": { "border_bottom": "1px dotted #222", "width": "220px", "padding_bottom": "4px" }
          },
          {
            "name": "date_period_leave",
            "type": "text",
            "label": "Date & Period of leave / छुट्टी की तारीख और अवधि",
            "style": { "border_bottom": "1px dotted #222", "width": "220px", "padding_bottom": "4px" }
          },
          {
            "name": "reason_leave",
            "type": "text",
            "label": "Reason for leave / छुट्टी का कारण",
            "style": { "border_bottom": "1px dotted #222", "width": "220px", "padding_bottom": "4px" }
          },
          {
            "name": "address_during_leave",
            "type": "text",
            "label": "Address during leave / छुट्टी के दौरान पता",
            "style": { "border_bottom": "1px dotted #222", "width": "220px", "padding_bottom": "4px" }
          },
          {
            "name": "station_permission_required",
            "type": "checkbox",
            "label": "Whether permission to leave the station is required / क्या स्टेशन छोड़ने की अनुमति चाहिए ?",
            "style": { "margin_left": "8px" }
          },
          {
            "name": "permission_address_during_leave",
            "type": "text",
            "label": "If yes, address during the leave / यदि हां, तो छुट्टी के दौरान पता",
            "style": { "border_bottom": "1px dotted #222", "width": "220px", "padding_bottom": "4px" }
          },
          {
            "name": "date",
            "type": "text",
            "label": "Date / तारीख",
            "style": { "border_bottom": "1px dotted #222", "width": "180px", "padding_bottom": "4px", "margin_top": "20px" }
          },
          {
            "name": "signature_of_applicant",
            "type": "text",
            "label": "Signature of applicant / आवेदक के हस्ताक्षर",
            "style": { "border_bottom": "1px dotted #222", "width": "180px", "padding_bottom": "4px" }
          },
          {
            "name": "remarks_controlling_officer",
            "type": "textarea",
            "label": "Remarks of controlling officer / नियंत्रण अधिकारी की टिप्पणी",
            "style": { "border_bottom": "1px dotted #222", "width": "260px", "padding_bottom": "4px", "margin_top": "16px" }
          },
          {
            "name": "sanctioned",
            "type": "checkbox",
            "label": "Sanctioned / Not Sanctioned / स्वीकृत/अस्वीकृत",
            "style": { "margin_left": "8px" }
          },
          {
            "name": "associate_director_sign",
            "type": "text",
            "label": "Associate Director",
            "style": { "border_bottom": "1px dotted #222", "width": "180px", "padding_bottom": "4px", "margin_top": "16px" }
          }
        ]
      }
    ]
  }
]


admin submit
{
  "form_id": 3,
  "user_id": 1,
  "submission_data": {
    "type_of_leave": "Casual Leave",
    "name_of_applicant": "Ravi Shankar",
    "designation": "Safety Officer",
    "dept_office_section": "Environment Safety",
    "date_period_leave": "2025-09-25 to 2025-09-30",
    "reason_leave": "Family function",
    "address_during_leave": "New Delhi",
    "station_permission_required": true,
    "permission_address_during_leave": "New Delhi Office",
    "date": "2025-09-20",
    "signature_of_applicant": "Ravi Shankar",
    "remarks_controlling_officer": "Approved without comments",
    "sanctioned": true,
    "associate_director_sign": "Arun Mehta"
  }
}


..................
security add 
[
  {
    "group_id": 4,
    "form_name": "Application of Permanent Identity Card",
    "form_template": {
      "header": "Application of Permanent Identity Card (Application and Record Card)",
      "styles": {
        "font_family": "Arial, sans-serif",
        "font_size": "13px",
        "header_align": "center",
        "table_spacing": "18px",
        "label_width": "44%",
        "value_width": "56%",
        "border_none": "true",
        "label_padding": "8px 4px",
        "value_border_bottom": "1px dotted #222",
        "field_margin_bottom": "12px",
        "section_title_margin": "20px 0 8px 0"
      }
    },
    "pages": [
      {
        "title": "Permanent Identity Card Application",
        "fields": [
          { "name": "name_in_full", "type": "text", "label": "Name in full" },
          { "name": "post_held", "type": "text", "label": "Post held" },
          { "name": "gaz_non_gaz", "type": "text", "label": "Gaz/Non-Gaz" },
          { "name": "pay_scale_grade_pay", "type": "text", "label": "Pay Scale & Grade Pay" },
          { "name": "date_of_birth", "type": "date", "label": "Date of Birth" },
          { "name": "date_of_retirement", "type": "date", "label": "Date of Retirement" },
          { "name": "height", "type": "text", "label": "Height" },
          { "name": "visible_id_mark", "type": "text", "label": "Visible Identification Mark" },
          { "name": "full_office_address", "type": "text", "label": "Full Office address with telephone no." },
          { "name": "hair_colour", "type": "text", "label": "Hair Colour" },
          { "name": "eye_colour", "type": "text", "label": "Eyes Colour" },
          { "name": "blood_group", "type": "text", "label": "Blood Group" },
          { "name": "res_address_present", "type": "text", "label": "Residential Address (Present) with telephone no." },
          { "name": "res_address_permanent", "type": "text", "label": "Residential Address (Permanent) with telephone no." },
          { "name": "reason_for_issue", "type": "select", "label": "Reason For Issue", "options": ["New Transfer In", "Promotion On", "Replacement of Lost Card", "Replacement of Damaged Card", "New Appointment", "First Issue"] },
          { "name": "left_thumb_impression", "type": "file", "label": "Left Thumb impression" },
          { "name": "signature_of_applicant", "type": "file", "label": "Signature of Applicant" }
        ]
      },
      {
        "title": "Certificate Verification",
        "fields": [
          { "name": "certificate_antecedents_name", "type": "text", "label": "Certificate Antecedents Name" },
          { "name": "relationship", "type": "text", "label": "S/D/o" },
          { "name": "sign_group_head", "type": "file", "label": "Sign Group Head" },
          { "name": "adm_authority_signature", "type": "file", "label": "Signature of ADM Authority" },
          { "name": "adm_authority_name", "type": "text", "label": "Name (ADM Authority)" },
          { "name": "adm_authority_designation", "type": "text", "label": "Designation" },
          { "name": "adm_authority_office", "type": "text", "label": "Office" }
        ]
      },
      {
        "title": "Document Attachments",
        "fields": [
          { "name": "appointment_order", "type": "file", "label": "Appointment/Posting/Transfer/Promotion order" },
          { "name": "movement_order", "type": "file", "label": "Movement order" },
          { "name": "old_perm_id_card_photo", "type": "file", "label": "Old Permanent Identity Card Photocopy" },
          { "name": "joining_report", "type": "file", "label": "Joining Report/ Charge Assumption Report" },
          { "name": "old_id_card_destruction_cert", "type": "file", "label": "Destruction Certificate of Old Permanent Identity Card" }
        ]
      }
    ]
  }
]


security submit

{
  "form_id": 4,
  "user_id": 1,
  "submission_data": {
    "name_in_full": "Rajesh Kumar",
    "post_held": "Senior Officer",
    "gaz_non_gaz": "Gazetted",
    "pay_scale_grade_pay": "Scale 8 / 5400",
    "date_of_birth": "1980-07-15",
    "date_of_retirement": "2040-07-15",
    "height": "5 ft 8 in",
    "visible_id_mark": "Mole on left cheek",
    "full_office_address": "123, Example Office Building, New Delhi - 110001, Tel: 011-23456789",
    "hair_colour": "Black",
    "eye_colour": "Brown",
    "blood_group": "B+",
    "res_address_present": "Flat No. 12, Green Apartments, Delhi - 110035, Tel: 011-98765432",
    "res_address_permanent": "House No. 45, Old Colony, Lucknow - 226001, Tel: 0522-1234567",
    "reason_for_issue": "New Appointment",
    "left_thumb_impression": "Left thumb impression file placeholder text",
    "signature_of_applicant": "Signature of applicant file placeholder text",

    "certificate_antecedents_name": "Rajesh Kumar",
    "relationship": "S/o Late Ram Kumar",
    "sign_group_head": "Sign group head file placeholder text",
    "adm_authority_signature": "ADM authority signature file placeholder text",
    "adm_authority_name": "Anita Singh",
    "adm_authority_designation": "ADM Authority",
    "adm_authority_office": "Delhi Office",

    "appointment_order": "Appointment/Posting/Transfer/Promotion order document placeholder",
    "movement_order": "Movement order document placeholder",
    "old_perm_id_card_photo": "Old permanent identity card photocopy placeholder",
    "joining_report": "Joining report/Charge assumption report placeholder",
    "old_id_card_destruction_cert": "Destruction certificate of old permanent identity card placeholder"
  }
}

.........

......................................................................................................
qrs-it  g [
  {
    "group_id": 2,
    "form_name": "Request for Booking of Video Conference (VC)",
    "form_template": {
      "header": "Request for Booking of Video Conference (VC)",
      "styles": {
        "font_family": "Arial, sans-serif",
        "font_size": "13px",
        "header_align": "center",
        "table_spacing": "18px",
        "label_width": "44%",
        "value_width": "56%",
        "border_none": "true",
        "label_padding": "8px 4px",
        "value_border_bottom": "1px dotted #222",
        "field_margin_bottom": "12px",
        "section_title_margin": "20px 0 8px 0"
      }
    },
    "pages": [
      {
        "title": "VC Booking Information",
        "fields": [
          { "name": "request_date", "type": "date", "label": "Request Date" },
          { "name": "start_time", "type": "text", "label": "Start Time" },
          { "name": "duration", "type": "text", "label": "Duration" },
          { "name": "requisition_officer", "type": "text", "label": "Requisition Officer" },
          { "name": "mobile_no", "type": "text", "label": "Mobile No. (+91)" },
          { "name": "group", "type": "text", "label": "Group" },
          { "name": "ext_no", "type": "text", "label": "Ext. No." },
          { "name": "internal_attendees", "type": "number", "label": "No. of persons attending VC (Internal)" },
          { "name": "external_attendees", "type": "number", "label": "No. of persons attending VC (External)" },
          { "name": "subject_of_conference", "type": "textarea", "label": "Subject of Conference" },
          { "name": "participating_lab_details", "type": "textarea", "label": "Participating Lab with contact details of person/Network Administrator" }
        ]
      },
      {
        "title": "Authorization & Office Use",
        "fields": [
          { "name": "ad_group_head_signature", "type": "file", "label": "AD/Group Head Signature" },
          { "name": "officer_signature", "type": "file", "label": "Officer's Signature" },
          { "name": "ad_qrsit_signature", "type": "file", "label": "AD QRS&IT Signature" },
          { "name": "vc_network", "type": "text", "label": "VC Network (Office Use)" },
          { "name": "ip_details", "type": "text", "label": "IP Details (Office Use)" }
        ]
      }
    ]
  }
]
.......
qrs it h 
[
  {
    "group_id": 2,
    "form_name": "COG User Account Request Form",
    "form_template": {
      "header": "Controlled One-Way Gateway (COG)\nRequest Form for Creation of COG User-Account\nfor Transferring Files from CIAG Internet to DRONA\nForm No. COG-3",
      "styles": {
        "font_family": "Arial, sans-serif",
        "font_size": "13px",
        "header_align": "center",
        "table_spacing": "18px",
        "label_width": "44%",
        "value_width": "56%",
        "border_none": "true",
        "label_padding": "8px 4px",
        "value_border_bottom": "1px dotted #222",
        "field_margin_bottom": "12px",
        "section_title_margin": "20px 0 8px 0"
      }
    },
    "pages": [
      {
        "title": "COG User Account Request Form",
        "fields": [
          { "name": "user_name", "type": "text", "label": "I. Name of the User" },
          { "name": "designation", "type": "text", "label": "II. Designation" },
          { "name": "division_group", "type": "text", "label": "III. Division/Group" },
          { "name": "room_no", "type": "text", "label": "Room No." },
          { "name": "lab", "type": "text", "label": "IV. Lab" },
          { "name": "drdo_internet_mail_id", "type": "email", "label": "V. DRDO Internet Mail-id" },
          { "name": "drona_mail_id", "type": "email", "label": "VI. DRONA Mail-id" },
          { "name": "contact_no_mobile", "type": "text", "label": "VII. Contact No. (M)" },
          { "name": "contact_no_office", "type": "text", "label": "Contact No. (O)" },
          { 
            "name": "notes", 
            "type": "text", 
            "label": "Note:\n1. All fields in the form should be filled completely and the form should be duly approved.\n2. HQ users may submit the approved form directly to DIT&CS, whereas lab users may submit the form to lab ISO. Lab ISO send the scanned copy through mail to DRONA email-id of the concerned hardgom\n3. COG user-id account details would be mailed to the user at his/her DRONA email-id.\n4. Submission Time: 1000 to 1700 Hours (Working Days).\n5. Processing Time: within 3-4 minutes after file submission.\n6. MSWord, PowerPoint, PDF & Text Files are supported presently.",
            "readonly": true,
            "default": ""
          },
          { "name": "user_signature", "type": "file", "label": "(User Signature)" },
          { "name": "submission_date", "type": "date", "label": "Date:" },
          { "name": "division_head_signature", "type": "file", "label": "(Signature of Division Head/Director)" },
          { 
            "name": "from_iso", 
            "type": "text", 
            "label": "From",
            "readonly": true,
            "default": "ISO of the Lab"
          },
          { 
            "name": "to_cog", 
            "type": "text", 
            "label": "To",
            "readonly": true,
            "default": "COG Administrator\nOpp Room 150,\nDIT&CS, DRDO HQ"
          },
          { "name": "cog_user_id", "type": "text", "label": "COG User Id:" },
          { "name": "cog_administrator_signature", "type": "file", "label": "COG Administrator" },
          { 
            "name": "lan_admin_instruction", 
            "type": "text", 
            "label": "LAN Administration, Installation of Winscp Utility at user's CIAG Internet PC",
            "readonly": true,
            "default": ""
          },
          { "name": "ditcs_signature", "type": "file", "label": "DIT&CS" },
          { "name": "admin_date", "type": "date", "label": "Date" }
        ]
      }
    ]
  }
]

.........
qrs it i

[
  {
    "group_id": 2,
    "form_name": "Registration Form for CFEES e-Portal",
    "form_template": {
      "header": "Registration Form for CFEES e-Portal",
      "styles": {
        "font_family": "Arial, sans-serif",
        "font_size": "13px",
        "header_align": "center",
        "table_spacing": "18px",
        "label_width": "44%",
        "value_width": "56%",
        "border_none": "true",
        "label_padding": "8px 4px",
        "value_border_bottom": "1px dotted #222",
        "field_margin_bottom": "12px",
        "section_title_margin": "20px 0 8px 0"
      }
    },
    "pages": [
      {
        "title": "Registration Form for CFEES e-Portal",
        "fields": [
          { "name": "form_date", "type": "date", "label": "Date:" },
          { "name": "employee_name", "type": "text", "label": "1. Employee Name:" },
          { "name": "designation", "type": "text", "label": "2. Designation:" },
          { "name": "cadre_type", "type": "text", "label": "3. Cadre Type:\n4. (DRDS/DRTC/Admin Allied/other)" },
          { "name": "email_id", "type": "email", "label": "5. Email ID:\n6. (DRONA/Internet)" },
          { "name": "group", "type": "text", "label": "7. Group:" },
          { "name": "gender", "type": "select", "label": "8. Gender:", "options": ["Male", "Female", "Other"] },
          { "name": "date_of_birth", "type": "date", "label": "9. Date of Birth:" },
          { "name": "official_telephone", "type": "text", "label": "10. Official Telephone Number/ Intercom:" },
          { "name": "mobile_number", "type": "text", "label": "11. Mobile Number:" },
          { "name": "user_name_bio_metric", "type": "text", "label": "12. User Name / Bio Metric Attendance ID:" },
          { "name": "leave_recommending_officer", "type": "text", "label": "13. Leave Recommending Officer Name (For Mayurpankh only)" },
          { "name": "leave_sanctioning_officer", "type": "text", "label": "14. Leave Sanctioning Officer (For Mayurpankh only)" },
          { "name": "user_signature", "type": "file", "label": "(User Signature)" },
          { 
            "name": "group_head_ad", 
            "type": "text", 
            "label": "Group Head/AD",
            "readonly": true,
            "default": ""
          },
          { 
            "name": "to_ad_qrs_it", 
            "type": "text", 
            "label": "To:\nAD QRS&IT",
            "readonly": true,
            "default": "AD QRS&IT"
          }
        ]
      }
    ]
  }
]
......

