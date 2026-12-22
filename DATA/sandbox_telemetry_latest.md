# sandbox_telemetry_parse — 2026-12-22 18:59:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7818829 lines=16961
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7628 |
| `process_role_sample` | 7628 |
| `store_fuse_start` | 1693 |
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
| `chromeBrowserPssKb` | {'int': 7628} |
| `chromeGpuPssKb` | {'int': 7628} |
| `chromeOtherPssKb` | {'int': 7628} |
| `chromeProcesses` | {'int': 7628} |
| `chromeProfiles` | {'int': 7628} |
| `chromeRendererMaxPssKb` | {'int': 7628} |
| `chromeRendererPssKb` | {'int': 7628} |
| `chromeRenderers` | {'int': 7628} |
| `chromeTabs` | {'int': 7628} |
| `chromeTabsProbedProfiles` | {'int': 7628} |
| `chromeUtilityPssKb` | {'int': 7628} |
| `desktopPssKb` | {'int': 7628} |
| `hostPssKb` | {'int': 7628} |
| `kind` | {'str': 7628} |
| `memAvailableKb` | {'int': 7628} |
| `memTotalKb` | {'int': 7628} |
| `otherPssKb` | {'int': 7628} |
| `processes` | {'int': 7628} |
| `pssFallbackProcesses` | {'int': 7628} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7628} |
| `boundedLogPssKb` | {'int': 7628} |
| `boxNodeOtherPssKb` | {'int': 7628} |
| `cookiePersistPssKb` | {'int': 7628} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7628} |
| `execDaemonWindowProcesses` | {'int': 7628} |
| `execDaemonWindowPssKb` | {'int': 7628} |
| `kind` | {'str': 7628} |
| `playwrightServerPssKb` | {'int': 7628} |
| `playwrightWorkerPssKb` | {'int': 7628} |
| `sandHostPssKb` | {'int': 7628} |
| `sessionSyncPssKb` | {'int': 7628} |
| `supervisorPssKb` | {'int': 7628} |
| `uaGovernorPssKb` | {'int': 7628} |
| `unrecognizedNodeProcesses` | {'int': 7628} |
| `unrecognizedNodePssKb` | {'int': 7628} |
| `webBotAuthPssKb` | {'int': 7628} |
| `windowRouterPssKb` | {'int': 7628} |
| `xfcePanelPssKb` | {'int': 7628} |
| `xvfbPssKb` | {'int': 7628} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1693} |
| `kind` | {'str': 1693} |
| `source` | {'str': 1693} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7628 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
