# sandbox_telemetry_parse — 2026-12-16 15:02:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3740943 lines=8166
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3647 |
| `process_role_sample` | 3647 |
| `store_fuse_start` | 862 |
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
| `chromeBrowserPssKb` | {'int': 3647} |
| `chromeGpuPssKb` | {'int': 3647} |
| `chromeOtherPssKb` | {'int': 3647} |
| `chromeProcesses` | {'int': 3647} |
| `chromeProfiles` | {'int': 3647} |
| `chromeRendererMaxPssKb` | {'int': 3647} |
| `chromeRendererPssKb` | {'int': 3647} |
| `chromeRenderers` | {'int': 3647} |
| `chromeTabs` | {'int': 3647} |
| `chromeTabsProbedProfiles` | {'int': 3647} |
| `chromeUtilityPssKb` | {'int': 3647} |
| `desktopPssKb` | {'int': 3647} |
| `hostPssKb` | {'int': 3647} |
| `kind` | {'str': 3647} |
| `memAvailableKb` | {'int': 3647} |
| `memTotalKb` | {'int': 3647} |
| `otherPssKb` | {'int': 3647} |
| `processes` | {'int': 3647} |
| `pssFallbackProcesses` | {'int': 3647} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3647} |
| `boundedLogPssKb` | {'int': 3647} |
| `boxNodeOtherPssKb` | {'int': 3647} |
| `cookiePersistPssKb` | {'int': 3647} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3647} |
| `execDaemonWindowProcesses` | {'int': 3647} |
| `execDaemonWindowPssKb` | {'int': 3647} |
| `kind` | {'str': 3647} |
| `playwrightServerPssKb` | {'int': 3647} |
| `playwrightWorkerPssKb` | {'int': 3647} |
| `sandHostPssKb` | {'int': 3647} |
| `sessionSyncPssKb` | {'int': 3647} |
| `supervisorPssKb` | {'int': 3647} |
| `uaGovernorPssKb` | {'int': 3647} |
| `unrecognizedNodeProcesses` | {'int': 3647} |
| `unrecognizedNodePssKb` | {'int': 3647} |
| `webBotAuthPssKb` | {'int': 3647} |
| `windowRouterPssKb` | {'int': 3647} |
| `xfcePanelPssKb` | {'int': 3647} |
| `xvfbPssKb` | {'int': 3647} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 862} |
| `kind` | {'str': 862} |
| `source` | {'str': 862} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3647 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
