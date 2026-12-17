# sandbox_telemetry_parse — 2026-12-17 01:23:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4226365 lines=9195
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4121 |
| `process_role_sample` | 4121 |
| `store_fuse_start` | 943 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 4121} |
| `chromeGpuPssKb` | {'int': 4121} |
| `chromeOtherPssKb` | {'int': 4121} |
| `chromeProcesses` | {'int': 4121} |
| `chromeProfiles` | {'int': 4121} |
| `chromeRendererMaxPssKb` | {'int': 4121} |
| `chromeRendererPssKb` | {'int': 4121} |
| `chromeRenderers` | {'int': 4121} |
| `chromeTabs` | {'int': 4121} |
| `chromeTabsProbedProfiles` | {'int': 4121} |
| `chromeUtilityPssKb` | {'int': 4121} |
| `desktopPssKb` | {'int': 4121} |
| `hostPssKb` | {'int': 4121} |
| `kind` | {'str': 4121} |
| `memAvailableKb` | {'int': 4121} |
| `memTotalKb` | {'int': 4121} |
| `otherPssKb` | {'int': 4121} |
| `processes` | {'int': 4121} |
| `pssFallbackProcesses` | {'int': 4121} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4121} |
| `boundedLogPssKb` | {'int': 4121} |
| `boxNodeOtherPssKb` | {'int': 4121} |
| `cookiePersistPssKb` | {'int': 4121} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4121} |
| `execDaemonWindowProcesses` | {'int': 4121} |
| `execDaemonWindowPssKb` | {'int': 4121} |
| `kind` | {'str': 4121} |
| `playwrightServerPssKb` | {'int': 4121} |
| `playwrightWorkerPssKb` | {'int': 4121} |
| `sandHostPssKb` | {'int': 4121} |
| `sessionSyncPssKb` | {'int': 4121} |
| `supervisorPssKb` | {'int': 4121} |
| `uaGovernorPssKb` | {'int': 4121} |
| `unrecognizedNodeProcesses` | {'int': 4121} |
| `unrecognizedNodePssKb` | {'int': 4121} |
| `webBotAuthPssKb` | {'int': 4121} |
| `windowRouterPssKb` | {'int': 4121} |
| `xfcePanelPssKb` | {'int': 4121} |
| `xvfbPssKb` | {'int': 4121} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 943} |
| `kind` | {'str': 943} |
| `source` | {'str': 943} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4121 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
