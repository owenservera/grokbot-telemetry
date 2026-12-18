# sandbox_telemetry_parse — 2026-12-18 06:21:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5531701 lines=12000
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5394 |
| `process_role_sample` | 5394 |
| `store_fuse_start` | 1202 |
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
| `chromeBrowserPssKb` | {'int': 5394} |
| `chromeGpuPssKb` | {'int': 5394} |
| `chromeOtherPssKb` | {'int': 5394} |
| `chromeProcesses` | {'int': 5394} |
| `chromeProfiles` | {'int': 5394} |
| `chromeRendererMaxPssKb` | {'int': 5394} |
| `chromeRendererPssKb` | {'int': 5394} |
| `chromeRenderers` | {'int': 5394} |
| `chromeTabs` | {'int': 5394} |
| `chromeTabsProbedProfiles` | {'int': 5394} |
| `chromeUtilityPssKb` | {'int': 5394} |
| `desktopPssKb` | {'int': 5394} |
| `hostPssKb` | {'int': 5394} |
| `kind` | {'str': 5394} |
| `memAvailableKb` | {'int': 5394} |
| `memTotalKb` | {'int': 5394} |
| `otherPssKb` | {'int': 5394} |
| `processes` | {'int': 5394} |
| `pssFallbackProcesses` | {'int': 5394} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5394} |
| `boundedLogPssKb` | {'int': 5394} |
| `boxNodeOtherPssKb` | {'int': 5394} |
| `cookiePersistPssKb` | {'int': 5394} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5394} |
| `execDaemonWindowProcesses` | {'int': 5394} |
| `execDaemonWindowPssKb` | {'int': 5394} |
| `kind` | {'str': 5394} |
| `playwrightServerPssKb` | {'int': 5394} |
| `playwrightWorkerPssKb` | {'int': 5394} |
| `sandHostPssKb` | {'int': 5394} |
| `sessionSyncPssKb` | {'int': 5394} |
| `supervisorPssKb` | {'int': 5394} |
| `uaGovernorPssKb` | {'int': 5394} |
| `unrecognizedNodeProcesses` | {'int': 5394} |
| `unrecognizedNodePssKb` | {'int': 5394} |
| `webBotAuthPssKb` | {'int': 5394} |
| `windowRouterPssKb` | {'int': 5394} |
| `xfcePanelPssKb` | {'int': 5394} |
| `xvfbPssKb` | {'int': 5394} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1202} |
| `kind` | {'str': 1202} |
| `source` | {'str': 1202} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5394 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
