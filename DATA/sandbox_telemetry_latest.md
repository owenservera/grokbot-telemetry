# sandbox_telemetry_parse — 2026-12-23 00:34:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8040455 lines=17447
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7843 |
| `process_role_sample` | 7843 |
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
| `chromeBrowserPssKb` | {'int': 7843} |
| `chromeGpuPssKb` | {'int': 7843} |
| `chromeOtherPssKb` | {'int': 7843} |
| `chromeProcesses` | {'int': 7843} |
| `chromeProfiles` | {'int': 7843} |
| `chromeRendererMaxPssKb` | {'int': 7843} |
| `chromeRendererPssKb` | {'int': 7843} |
| `chromeRenderers` | {'int': 7843} |
| `chromeTabs` | {'int': 7843} |
| `chromeTabsProbedProfiles` | {'int': 7843} |
| `chromeUtilityPssKb` | {'int': 7843} |
| `desktopPssKb` | {'int': 7843} |
| `hostPssKb` | {'int': 7843} |
| `kind` | {'str': 7843} |
| `memAvailableKb` | {'int': 7843} |
| `memTotalKb` | {'int': 7843} |
| `otherPssKb` | {'int': 7843} |
| `processes` | {'int': 7843} |
| `pssFallbackProcesses` | {'int': 7843} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7843} |
| `boundedLogPssKb` | {'int': 7843} |
| `boxNodeOtherPssKb` | {'int': 7843} |
| `cookiePersistPssKb` | {'int': 7843} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7843} |
| `execDaemonWindowProcesses` | {'int': 7843} |
| `execDaemonWindowPssKb` | {'int': 7843} |
| `kind` | {'str': 7843} |
| `playwrightServerPssKb` | {'int': 7843} |
| `playwrightWorkerPssKb` | {'int': 7843} |
| `sandHostPssKb` | {'int': 7843} |
| `sessionSyncPssKb` | {'int': 7843} |
| `supervisorPssKb` | {'int': 7843} |
| `uaGovernorPssKb` | {'int': 7843} |
| `unrecognizedNodeProcesses` | {'int': 7843} |
| `unrecognizedNodePssKb` | {'int': 7843} |
| `webBotAuthPssKb` | {'int': 7843} |
| `windowRouterPssKb` | {'int': 7843} |
| `xfcePanelPssKb` | {'int': 7843} |
| `xvfbPssKb` | {'int': 7843} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1749} |
| `kind` | {'str': 1749} |
| `source` | {'str': 1749} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7843 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
