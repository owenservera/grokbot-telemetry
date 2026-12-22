# sandbox_telemetry_parse — 2026-12-23 00:29:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8034383 lines=17435
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7837 |
| `process_role_sample` | 7837 |
| `store_fuse_start` | 1749 |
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
| `chromeBrowserPssKb` | {'int': 7837} |
| `chromeGpuPssKb` | {'int': 7837} |
| `chromeOtherPssKb` | {'int': 7837} |
| `chromeProcesses` | {'int': 7837} |
| `chromeProfiles` | {'int': 7837} |
| `chromeRendererMaxPssKb` | {'int': 7837} |
| `chromeRendererPssKb` | {'int': 7837} |
| `chromeRenderers` | {'int': 7837} |
| `chromeTabs` | {'int': 7837} |
| `chromeTabsProbedProfiles` | {'int': 7837} |
| `chromeUtilityPssKb` | {'int': 7837} |
| `desktopPssKb` | {'int': 7837} |
| `hostPssKb` | {'int': 7837} |
| `kind` | {'str': 7837} |
| `memAvailableKb` | {'int': 7837} |
| `memTotalKb` | {'int': 7837} |
| `otherPssKb` | {'int': 7837} |
| `processes` | {'int': 7837} |
| `pssFallbackProcesses` | {'int': 7837} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7837} |
| `boundedLogPssKb` | {'int': 7837} |
| `boxNodeOtherPssKb` | {'int': 7837} |
| `cookiePersistPssKb` | {'int': 7837} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7837} |
| `execDaemonWindowProcesses` | {'int': 7837} |
| `execDaemonWindowPssKb` | {'int': 7837} |
| `kind` | {'str': 7837} |
| `playwrightServerPssKb` | {'int': 7837} |
| `playwrightWorkerPssKb` | {'int': 7837} |
| `sandHostPssKb` | {'int': 7837} |
| `sessionSyncPssKb` | {'int': 7837} |
| `supervisorPssKb` | {'int': 7837} |
| `uaGovernorPssKb` | {'int': 7837} |
| `unrecognizedNodeProcesses` | {'int': 7837} |
| `unrecognizedNodePssKb` | {'int': 7837} |
| `webBotAuthPssKb` | {'int': 7837} |
| `windowRouterPssKb` | {'int': 7837} |
| `xfcePanelPssKb` | {'int': 7837} |
| `xvfbPssKb` | {'int': 7837} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1749} |
| `kind` | {'str': 1749} |
| `source` | {'str': 1749} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7837 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
