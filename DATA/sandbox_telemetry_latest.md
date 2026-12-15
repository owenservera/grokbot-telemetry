# sandbox_telemetry_parse — 2026-12-15 04:42:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2256881 lines=4955
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2203 |
| `process_role_sample` | 2203 |
| `store_fuse_start` | 541 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2203} |
| `chromeGpuPssKb` | {'int': 2203} |
| `chromeOtherPssKb` | {'int': 2203} |
| `chromeProcesses` | {'int': 2203} |
| `chromeProfiles` | {'int': 2203} |
| `chromeRendererMaxPssKb` | {'int': 2203} |
| `chromeRendererPssKb` | {'int': 2203} |
| `chromeRenderers` | {'int': 2203} |
| `chromeTabs` | {'int': 2203} |
| `chromeTabsProbedProfiles` | {'int': 2203} |
| `chromeUtilityPssKb` | {'int': 2203} |
| `desktopPssKb` | {'int': 2203} |
| `hostPssKb` | {'int': 2203} |
| `kind` | {'str': 2203} |
| `memAvailableKb` | {'int': 2203} |
| `memTotalKb` | {'int': 2203} |
| `otherPssKb` | {'int': 2203} |
| `processes` | {'int': 2203} |
| `pssFallbackProcesses` | {'int': 2203} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2203} |
| `boundedLogPssKb` | {'int': 2203} |
| `boxNodeOtherPssKb` | {'int': 2203} |
| `cookiePersistPssKb` | {'int': 2203} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2203} |
| `execDaemonWindowProcesses` | {'int': 2203} |
| `execDaemonWindowPssKb` | {'int': 2203} |
| `kind` | {'str': 2203} |
| `playwrightServerPssKb` | {'int': 2203} |
| `playwrightWorkerPssKb` | {'int': 2203} |
| `sandHostPssKb` | {'int': 2203} |
| `sessionSyncPssKb` | {'int': 2203} |
| `supervisorPssKb` | {'int': 2203} |
| `uaGovernorPssKb` | {'int': 2203} |
| `unrecognizedNodeProcesses` | {'int': 2203} |
| `unrecognizedNodePssKb` | {'int': 2203} |
| `webBotAuthPssKb` | {'int': 2203} |
| `windowRouterPssKb` | {'int': 2203} |
| `xfcePanelPssKb` | {'int': 2203} |
| `xvfbPssKb` | {'int': 2203} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 541} |
| `kind` | {'str': 541} |
| `source` | {'str': 541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2203 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
