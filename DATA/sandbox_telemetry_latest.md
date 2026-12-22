# sandbox_telemetry_parse — 2026-12-22 22:04:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7940496 lines=17228
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7746 |
| `process_role_sample` | 7746 |
| `store_fuse_start` | 1724 |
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
| `chromeBrowserPssKb` | {'int': 7746} |
| `chromeGpuPssKb` | {'int': 7746} |
| `chromeOtherPssKb` | {'int': 7746} |
| `chromeProcesses` | {'int': 7746} |
| `chromeProfiles` | {'int': 7746} |
| `chromeRendererMaxPssKb` | {'int': 7746} |
| `chromeRendererPssKb` | {'int': 7746} |
| `chromeRenderers` | {'int': 7746} |
| `chromeTabs` | {'int': 7746} |
| `chromeTabsProbedProfiles` | {'int': 7746} |
| `chromeUtilityPssKb` | {'int': 7746} |
| `desktopPssKb` | {'int': 7746} |
| `hostPssKb` | {'int': 7746} |
| `kind` | {'str': 7746} |
| `memAvailableKb` | {'int': 7746} |
| `memTotalKb` | {'int': 7746} |
| `otherPssKb` | {'int': 7746} |
| `processes` | {'int': 7746} |
| `pssFallbackProcesses` | {'int': 7746} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7746} |
| `boundedLogPssKb` | {'int': 7746} |
| `boxNodeOtherPssKb` | {'int': 7746} |
| `cookiePersistPssKb` | {'int': 7746} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7746} |
| `execDaemonWindowProcesses` | {'int': 7746} |
| `execDaemonWindowPssKb` | {'int': 7746} |
| `kind` | {'str': 7746} |
| `playwrightServerPssKb` | {'int': 7746} |
| `playwrightWorkerPssKb` | {'int': 7746} |
| `sandHostPssKb` | {'int': 7746} |
| `sessionSyncPssKb` | {'int': 7746} |
| `supervisorPssKb` | {'int': 7746} |
| `uaGovernorPssKb` | {'int': 7746} |
| `unrecognizedNodeProcesses` | {'int': 7746} |
| `unrecognizedNodePssKb` | {'int': 7746} |
| `webBotAuthPssKb` | {'int': 7746} |
| `windowRouterPssKb` | {'int': 7746} |
| `xfcePanelPssKb` | {'int': 7746} |
| `xvfbPssKb` | {'int': 7746} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1724} |
| `kind` | {'str': 1724} |
| `source` | {'str': 1724} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7746 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
