# sandbox_telemetry_parse — 2026-12-16 06:41:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3372841 lines=7381
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3288 |
| `process_role_sample` | 3288 |
| `store_fuse_start` | 795 |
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
| `chromeBrowserPssKb` | {'int': 3288} |
| `chromeGpuPssKb` | {'int': 3288} |
| `chromeOtherPssKb` | {'int': 3288} |
| `chromeProcesses` | {'int': 3288} |
| `chromeProfiles` | {'int': 3288} |
| `chromeRendererMaxPssKb` | {'int': 3288} |
| `chromeRendererPssKb` | {'int': 3288} |
| `chromeRenderers` | {'int': 3288} |
| `chromeTabs` | {'int': 3288} |
| `chromeTabsProbedProfiles` | {'int': 3288} |
| `chromeUtilityPssKb` | {'int': 3288} |
| `desktopPssKb` | {'int': 3288} |
| `hostPssKb` | {'int': 3288} |
| `kind` | {'str': 3288} |
| `memAvailableKb` | {'int': 3288} |
| `memTotalKb` | {'int': 3288} |
| `otherPssKb` | {'int': 3288} |
| `processes` | {'int': 3288} |
| `pssFallbackProcesses` | {'int': 3288} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3288} |
| `boundedLogPssKb` | {'int': 3288} |
| `boxNodeOtherPssKb` | {'int': 3288} |
| `cookiePersistPssKb` | {'int': 3288} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3288} |
| `execDaemonWindowProcesses` | {'int': 3288} |
| `execDaemonWindowPssKb` | {'int': 3288} |
| `kind` | {'str': 3288} |
| `playwrightServerPssKb` | {'int': 3288} |
| `playwrightWorkerPssKb` | {'int': 3288} |
| `sandHostPssKb` | {'int': 3288} |
| `sessionSyncPssKb` | {'int': 3288} |
| `supervisorPssKb` | {'int': 3288} |
| `uaGovernorPssKb` | {'int': 3288} |
| `unrecognizedNodeProcesses` | {'int': 3288} |
| `unrecognizedNodePssKb` | {'int': 3288} |
| `webBotAuthPssKb` | {'int': 3288} |
| `windowRouterPssKb` | {'int': 3288} |
| `xfcePanelPssKb` | {'int': 3288} |
| `xvfbPssKb` | {'int': 3288} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 795} |
| `kind` | {'str': 795} |
| `source` | {'str': 795} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3288 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
