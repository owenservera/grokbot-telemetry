# sandbox_telemetry_parse — 2026-12-22 10:13:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7463981 lines=16191
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7283 |
| `process_role_sample` | 7283 |
| `store_fuse_start` | 1613 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7283} |
| `chromeGpuPssKb` | {'int': 7283} |
| `chromeOtherPssKb` | {'int': 7283} |
| `chromeProcesses` | {'int': 7283} |
| `chromeProfiles` | {'int': 7283} |
| `chromeRendererMaxPssKb` | {'int': 7283} |
| `chromeRendererPssKb` | {'int': 7283} |
| `chromeRenderers` | {'int': 7283} |
| `chromeTabs` | {'int': 7283} |
| `chromeTabsProbedProfiles` | {'int': 7283} |
| `chromeUtilityPssKb` | {'int': 7283} |
| `desktopPssKb` | {'int': 7283} |
| `hostPssKb` | {'int': 7283} |
| `kind` | {'str': 7283} |
| `memAvailableKb` | {'int': 7283} |
| `memTotalKb` | {'int': 7283} |
| `otherPssKb` | {'int': 7283} |
| `processes` | {'int': 7283} |
| `pssFallbackProcesses` | {'int': 7283} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7283} |
| `boundedLogPssKb` | {'int': 7283} |
| `boxNodeOtherPssKb` | {'int': 7283} |
| `cookiePersistPssKb` | {'int': 7283} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7283} |
| `execDaemonWindowProcesses` | {'int': 7283} |
| `execDaemonWindowPssKb` | {'int': 7283} |
| `kind` | {'str': 7283} |
| `playwrightServerPssKb` | {'int': 7283} |
| `playwrightWorkerPssKb` | {'int': 7283} |
| `sandHostPssKb` | {'int': 7283} |
| `sessionSyncPssKb` | {'int': 7283} |
| `supervisorPssKb` | {'int': 7283} |
| `uaGovernorPssKb` | {'int': 7283} |
| `unrecognizedNodeProcesses` | {'int': 7283} |
| `unrecognizedNodePssKb` | {'int': 7283} |
| `webBotAuthPssKb` | {'int': 7283} |
| `windowRouterPssKb` | {'int': 7283} |
| `xfcePanelPssKb` | {'int': 7283} |
| `xvfbPssKb` | {'int': 7283} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1613} |
| `kind` | {'str': 1613} |
| `source` | {'str': 1613} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7283 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
