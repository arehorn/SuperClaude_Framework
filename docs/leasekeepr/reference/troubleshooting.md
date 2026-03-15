# Troubleshooting & FAQs

---

## General

**Q: I didn't receive my invitation email.**
- Check your spam or junk folder.
- Ask your landlord or property manager to resend the invitation from **Settings → Team → [Your Name] → Resend Invite**.
- Ensure the email address on file is correct.
- Allow up to 5 minutes for delivery.

**Q: I forgot my password.**
1. Click **Forgot Password** on the login page.
2. Enter your email address.
3. Check your inbox for a reset link (valid for 24 hours).
4. If the link expires, repeat the process.

**Q: I can't log in even with the correct password.**
- Clear your browser cache and cookies, then try again.
- Try a different browser or incognito/private window.
- If you have 2FA enabled, ensure your authenticator app is showing a current code (check that your device clock is synced).
- Contact your landlord if your account may have been deactivated.

---

## Properties & Units

**Q: I added a property but I can't see it.**
- Refresh the page. If the issue persists, check **Settings → Team** to confirm you have access to that property.
- Property Managers only see properties they have been assigned to.

**Q: A unit is showing as Occupied but there is no active lease.**
- The unit may have a lease in `Pending Signature` status. Check **Leases** and look for drafts or pending items.
- If the issue persists, contact support.

**Q: I archived a property by mistake.**
- Go to **Properties → Archived** (filter).
- Select the property and click **Restore**.

---

## Leases

**Q: A tenant hasn't signed their lease — how do I send a reminder?**
1. Open the lease.
2. Under the **Signatures** section, click **Send Reminder** next to the unsigned party.
3. The tenant receives a new signing email.

**Q: I need to correct a mistake in a lease that has already been sent for signature.**
- Recall the lease by clicking **Withdraw** on the pending lease.
- Edit the draft and re-send for signature.
- All parties will need to re-sign.

**Q: Can I upload a lease document I created outside of leasekeepr?**
- Yes. When creating a lease, choose **Upload Document** instead of using the built-in template.
- Supported formats: PDF (TODO: confirm additional formats).

**Q: The lease status is stuck on "Pending Signature" even though everyone signed.**
- Refresh the page. Allow a few minutes after the final signature.
- If the status does not update within 30 minutes, contact support with the lease ID.

---

## Rent & Payments

**Q: A tenant paid in cash — how do I record it?**
1. Go to **Rent → [Tenant Name] → Record Payment**.
2. Select **Cash** as the payment method.
3. Enter the amount, date, and any notes.
4. Click **Save** — a receipt is generated.

**Q: A payment was recorded incorrectly. Can I edit or delete it?**
- Open the payment record and click **Edit** to correct the amount, date, or method.
- To remove a payment entirely, click **Delete Payment** (this action is logged in the activity log).

**Q: A tenant's payment shows as failed — what should I do?**
- Notify the tenant that the payment failed.
- Ask them to verify their payment method details and try again, or use an alternative method.
- Apply a late fee if the grace period has passed, per the lease terms.

**Q: Auto-pay is set up but payment didn't go through.**
- Check that the tenant's payment method is still valid (not expired or changed).
- Verify sufficient funds were available.
- The payment will appear as failed in **Rent → Payment History**.

---

## Maintenance

**Q: A tenant says they submitted a maintenance request but I can't see it.**
- Check the **Maintenance** tab and remove any active filters (status, property, etc.).
- Confirm the tenant used the correct account — they may have multiple email addresses.

**Q: I accidentally closed a maintenance request that isn't resolved yet.**
- Open **Maintenance → Closed** (filter by status).
- Click the request and change the status back to **In Progress**.

**Q: How do I handle an emergency maintenance request?**
1. In **Maintenance**, filter by **Priority: Emergency**.
2. Contact the tenant and/or vendor immediately by phone — don't rely solely on the app for emergencies.
3. Update the request status to **In Progress** and document all actions taken.

---

## Expenses

**Q: I uploaded a receipt but it's not showing.**
- Supported file types are: PDF, JPG, PNG (TODO: confirm size limit).
- Try re-uploading the file.
- Ensure the file is under the size limit.

**Q: How do I categorize a repair that spans multiple properties?**
- Log it as a separate expense on each affected property, splitting the amount as appropriate.

---

## API & Integrations

**Q: My API calls are returning `401 Unauthorized`.**
- Verify the API key is correct and hasn't been revoked.
- Ensure the `Authorization: Bearer YOUR_API_KEY` header is included in every request.
- Check that the key has not expired (TODO: confirm if keys expire).

**Q: My webhook endpoint isn't receiving events.**
- Ensure your endpoint is publicly accessible over HTTPS.
- Check **Settings → Webhooks → [Your Webhook] → Recent Deliveries** for logs.
- Verify your server is responding with a `2xx` status code within the timeout window.
- Check your server firewall rules allow inbound requests from leasekeepr IP ranges (TODO: publish IP list).

---

## Account & Billing

**Q: I need to change the account email address.**
1. Go to **Settings → Account → Email Address**.
2. Enter the new email and confirm with your password.
3. A verification email is sent to the new address — click the link to confirm the change.

**Q: I was charged unexpectedly.**
- Review your invoice at **Settings → Billing → Invoice History**.
- Common causes: plan upgrade, proration, or add-on charges.
- Contact support if you believe there is an error.

---

## Contacting Support

If you cannot resolve an issue with this guide:
- **In-app:** Click the **Help** icon or **Contact Support** in the navigation.
- **Email:** TODO: support@leasekeepr.com (confirm)
- **Response times:** TODO: confirm SLA by plan tier
- When contacting support, include: your account email, the affected property/lease/tenant ID, and a description of the issue with screenshots if possible.
