# sandbox_telemetry_parse — 2026-12-22 21:23:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7915702 lines=17173
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7722 |
| `process_role_sample` | 7722 |
| `store_fuse_start` | 1717 |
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
| `chromeBrowserPssKb` | {'int': 7722} |
| `chromeGpuPssKb` | {'int': 7722} |
| `chromeOtherPssKb` | {'int': 7722} |
| `chromeProcesses` | {'int': 7722} |
| `chromeProfiles` | {'int': 7722} |
| `chromeRendererMaxPssKb` | {'int': 7722} |
| `chromeRendererPssKb` | {'int': 7722} |
| `chromeRenderers` | {'int': 7722} |
| `chromeTabs` | {'int': 7722} |
| `chromeTabsProbedProfiles` | {'int': 7722} |
| `chromeUtilityPssKb` | {'int': 7722} |
| `desktopPssKb` | {'int': 7722} |
| `hostPssKb` | {'int': 7722} |
| `kind` | {'str': 7722} |
| `memAvailableKb` | {'int': 7722} |
| `memTotalKb` | {'int': 7722} |
| `otherPssKb` | {'int': 7722} |
| `processes` | {'int': 7722} |
| `pssFallbackProcesses` | {'int': 7722} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7722} |
| `boundedLogPssKb` | {'int': 7722} |
| `boxNodeOtherPssKb` | {'int': 7722} |
| `cookiePersistPssKb` | {'int': 7722} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7722} |
| `execDaemonWindowProcesses` | {'int': 7722} |
| `execDaemonWindowPssKb` | {'int': 7722} |
| `kind` | {'str': 7722} |
| `playwrightServerPssKb` | {'int': 7722} |
| `playwrightWorkerPssKb` | {'int': 7722} |
| `sandHostPssKb` | {'int': 7722} |
| `sessionSyncPssKb` | {'int': 7722} |
| `supervisorPssKb` | {'int': 7722} |
| `uaGovernorPssKb` | {'int': 7722} |
| `unrecognizedNodeProcesses` | {'int': 7722} |
| `unrecognizedNodePssKb` | {'int': 7722} |
| `webBotAuthPssKb` | {'int': 7722} |
| `windowRouterPssKb` | {'int': 7722} |
| `xfcePanelPssKb` | {'int': 7722} |
| `xvfbPssKb` | {'int': 7722} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1717} |
| `kind` | {'str': 1717} |
| `source` | {'str': 1717} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7722 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
