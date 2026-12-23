# sandbox_telemetry_parse — 2026-12-23 05:38:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8254880 lines=17906
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8052 |
| `process_role_sample` | 8052 |
| `store_fuse_start` | 1790 |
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
| `chromeBrowserPssKb` | {'int': 8052} |
| `chromeGpuPssKb` | {'int': 8052} |
| `chromeOtherPssKb` | {'int': 8052} |
| `chromeProcesses` | {'int': 8052} |
| `chromeProfiles` | {'int': 8052} |
| `chromeRendererMaxPssKb` | {'int': 8052} |
| `chromeRendererPssKb` | {'int': 8052} |
| `chromeRenderers` | {'int': 8052} |
| `chromeTabs` | {'int': 8052} |
| `chromeTabsProbedProfiles` | {'int': 8052} |
| `chromeUtilityPssKb` | {'int': 8052} |
| `desktopPssKb` | {'int': 8052} |
| `hostPssKb` | {'int': 8052} |
| `kind` | {'str': 8052} |
| `memAvailableKb` | {'int': 8052} |
| `memTotalKb` | {'int': 8052} |
| `otherPssKb` | {'int': 8052} |
| `processes` | {'int': 8052} |
| `pssFallbackProcesses` | {'int': 8052} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8052} |
| `boundedLogPssKb` | {'int': 8052} |
| `boxNodeOtherPssKb` | {'int': 8052} |
| `cookiePersistPssKb` | {'int': 8052} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8052} |
| `execDaemonWindowProcesses` | {'int': 8052} |
| `execDaemonWindowPssKb` | {'int': 8052} |
| `kind` | {'str': 8052} |
| `playwrightServerPssKb` | {'int': 8052} |
| `playwrightWorkerPssKb` | {'int': 8052} |
| `sandHostPssKb` | {'int': 8052} |
| `sessionSyncPssKb` | {'int': 8052} |
| `supervisorPssKb` | {'int': 8052} |
| `uaGovernorPssKb` | {'int': 8052} |
| `unrecognizedNodeProcesses` | {'int': 8052} |
| `unrecognizedNodePssKb` | {'int': 8052} |
| `webBotAuthPssKb` | {'int': 8052} |
| `windowRouterPssKb` | {'int': 8052} |
| `xfcePanelPssKb` | {'int': 8052} |
| `xvfbPssKb` | {'int': 8052} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1790} |
| `kind` | {'str': 1790} |
| `source` | {'str': 1790} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8052 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
