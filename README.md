# <img src="about/mark.svg" width="36" height="36" alt="" align="center"> S7aba | سحابة

<!-- film -->
![Ten seconds of an invented CloudTrail log: a quiet morning, then 23 questions in a row from one identity after a single command of S7aba](about/flow.gif)

See your cloud account the way an intruder would.

**[How it works](https://github.3li.info/s7aba/)** | [بالعربية](#بالعربية)
<!-- /film -->

S7aba looks at a cloud account the way someone who broke into it would. It shows what the stolen identity can see, how it could turn itself into an administrator, and where it could go next. It is a set of Bash scripts for AWS, Azure, Google Cloud and Kubernetes, and سحابة is the Arabic word for cloud.

It is for a defender who wants to see their own account from that side before someone else does, and for a tester working under a contract.

> **Permission comes first.** Use S7aba only on an account you own, or with the written permission of its owner. `privesc`, `persist` and `cleanup` change the account: they grant rights, create working keys and delete things. Try them in an account made for testing, never in production, and begin every command with `--dry-run`. Entering an account without permission is a crime in Kuwait and the other Gulf states.

## Look without changing anything

It needs Bash 4, `curl`, `jq` and the command line of your cloud (`aws`, `az`, `gcloud` or `kubectl`), signed in as the identity you want to test.

```bash
git clone https://github.com/SiteQ8/S7aba.git
cd S7aba
./s7aba.sh -p azure recon                # what this identity sees
./s7aba.sh -p azure --dry-run privesc    # what it could turn itself into
./s7aba.sh -o html report                # one page with the findings
```

`-p` takes `aws`, `azure`, `gcp` or `k8s`. `-v` shows more. The logs go to `logs/` and the reports to `reports/`.

## The commands

| Command | What it does | Does it change the account? |
|---|---|---|
| `recon` | Lists who you are, what you may do, the services and networks you see, and what stands open: public storage, public databases, open firewall rules, secrets in settings | No, but it reads. To learn whether a secret can be opened on Azure and Google Cloud, it opens it. The value is not shown, and the reading is recorded |
| `privesc` | Compares your permissions with 54 known ways to gain more, and lists the ones that are open to you | Only if you answer yes and name one of them. With `--dry-run` it stops at the list |
| `lateral` | Lists trust between accounts, services and identities | No, but on AWS it tries to assume every role it finds, and `--dry-run` does not hold that back |
| `exfil` | Lists the data stores, file names that look sensitive, and the ways data could leave | No. It copies nothing |
| `persist` | Leaves a way back in, after you choose which one | **Yes.** With `--dry-run` it only says so |
| `cleanup` | Deletes what `persist` left | **Yes.** With `--dry-run` it only lists |
| `report` | Puts the findings of every run in one file, as text or HTML. The JSON file holds only their number | No |

## What to look for in your own account

These are the permissions behind the 54 paths. Each one is ordinary in the right hands and a way to full control in the wrong ones.

| Cloud | Paths | Permissions and roles |
|---|---|---|
| AWS | 14 | `iam:CreatePolicyVersion`, `iam:SetDefaultPolicyVersion`, `iam:AttachUserPolicy`, `iam:AttachGroupPolicy`, `iam:PutUserPolicy`, `iam:AddUserToGroup`, `iam:UpdateAssumeRolePolicy`, `iam:CreateAccessKey`, `lambda:UpdateFunctionCode`, `ssm:SendCommand`, and `iam:PassRole` together with `lambda:CreateFunction`, `ec2:RunInstances`, `cloudformation:CreateStack` or `glue:CreateDevEndpoint` |
| Azure | 15 | User Access Administrator, Contributor, Virtual Machine Contributor, Automation Contributor, Logic App Contributor, Key Vault Contributor, ownership of an app registration, the managed identity of a machine, consent given for the whole tenant |
| Google Cloud | 12 | `resourcemanager.projects.setIamPolicy`, `iam.serviceAccountKeys.create`, `iam.serviceAccounts.getAccessToken`, `iam.serviceAccounts.signBlob` or `signJwt`, `iam.roles.update`, `compute.instances.setMetadata`, `cloudbuild.builds.create`, `deploymentmanager.deployments.create`, `orgpolicy.policy.set`, and `iam.serviceAccounts.actAs` together with `compute.instances.create`, `cloudfunctions.functions.create` or `run.services.create` |
| Kubernetes | 13 | `create` on pods, pods/exec, rolebindings, clusterrolebindings, cronjobs, daemonsets and serviceaccounts/token, `get` on secrets, `patch` on pods, deployments and clusterroles, `escalate` on clusterroles, `impersonate` on users and serviceaccounts |

When one of them turns up, take it away from every person and workload that does not need it. Where it is needed, give it to one pipeline or for a limited time, and raise an alert when it is used.

## What your logs should show

Run a command in the test account, then ask the operations team what they saw. This is what they should find:

| Command | Trace |
|---|---|
| `privesc` on AWS | 23 calls to `SimulatePrincipalPolicy` in a row |
| `lateral` on AWS | `AssumeRole` for one role after another, with the session name `s7aba-test` |
| `recon` on Azure and Google Cloud | A secret read in each vault, or the latest version of each secret |
| `persist` on AWS | `CreateUser` for a name that starts with `svc-monitoring`, then `CreateAccessKey` and `AttachUserPolicy` with `AdministratorAccess` |
| `persist` on Azure | A new app registration with the same beginning, and the Contributor role on the subscription |
| `persist` on Google Cloud | A new service account that starts with `svc-monitor`, or a new key for an old one |
| `persist` on Kubernetes | A CronJob named `system-health-check` or a DaemonSet named `node-monitor` |

If nothing was seen, the gap is the finding.

## Before you use it

- **The log can hold working keys.** `persist` prints the key it creates and writes it to `logs/`. Delete the key and the log when the test ends.
- **`cleanup` finds its things by name, and it does not ask.** On Google Cloud it deletes every service account with Monitoring in its display name, and on AWS and Azure everything named `svc-monitoring`. If you have something of your own with such a name, it goes too. Run `--dry-run cleanup` first and read the list.
- **An empty answer is not a clean one.** This is version 1.0.0, and on AWS several commands stop early or come back with nothing. Read it as "not looked at".
- **It does not hide.** The cloud provider records what it does, which is the point of the exercise.

To report a problem in the tool itself, see [SECURITY.md](SECURITY.md). The conditions of use are in [NOTICE.md](NOTICE.md).

The AWS paths follow the research of [Rhino Security Labs](https://rhinosecuritylabs.com/).

<!-- about -->
## In my textbook

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="280" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

Chapter 8 of my textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/), says that a break-in to the cloud usually begins with an identity: a leaked key, or a role with more rights than it needs. S7aba puts that to the test in your own account, and the permissions and traces it brings up go into the next edition. The exercise for two is what chapter 20 calls purple teaming.

S7aba is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. [My other tools](https://github.3li.info/)

<br clear="both">

<div dir="rtl">

## بالعربية

<!-- film-ar -->
انظر إلى حسابك السحابي بعين المخترق.

**[شرحها](https://github.3li.info/s7aba/ar/)**
<!-- /film-ar -->

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="280" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

يقول فصل السحابة في كتابي [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/) إن الهوية هي جدار الحماية الجديد، وإن السجلات تروي كل ما حدث بشرط أن تكون مفعلة، وسحابة تختبر الجملتين في حسابك أنت، وما تكشفه من صلاحيات وآثار أراجع به الفصل للطبعة القادمة، أما التمرين فمكانه فصل المراقبة.

سحابة من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت، و[هذه بقية أدواتي](https://github.3li.info/ar/).

<br clear="both">

</div>
<!-- /about -->

## License

MIT, see [LICENSE](LICENSE).
