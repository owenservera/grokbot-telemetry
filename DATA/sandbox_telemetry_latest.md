# sandbox_telemetry_parse — 2026-12-22 07:45:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7367067 lines=15978
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7189 |
| `process_role_sample` | 7189 |
| `store_fuse_start` | 1588 |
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
| `chromeBrowserPssKb` | {'int': 7189} |
| `chromeGpuPssKb` | {'int': 7189} |
| `chromeOtherPssKb` | {'int': 7189} |
| `chromeProcesses` | {'int': 7189} |
| `chromeProfiles` | {'int': 7189} |
| `chromeRendererMaxPssKb` | {'int': 7189} |
| `chromeRendererPssKb` | {'int': 7189} |
| `chromeRenderers` | {'int': 7189} |
| `chromeTabs` | {'int': 7189} |
| `chromeTabsProbedProfiles` | {'int': 7189} |
| `chromeUtilityPssKb` | {'int': 7189} |
| `desktopPssKb` | {'int': 7189} |
| `hostPssKb` | {'int': 7189} |
| `kind` | {'str': 7189} |
| `memAvailableKb` | {'int': 7189} |
| `memTotalKb` | {'int': 7189} |
| `otherPssKb` | {'int': 7189} |
| `processes` | {'int': 7189} |
| `pssFallbackProcesses` | {'int': 7189} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7189} |
| `boundedLogPssKb` | {'int': 7189} |
| `boxNodeOtherPssKb` | {'int': 7189} |
| `cookiePersistPssKb` | {'int': 7189} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7189} |
| `execDaemonWindowProcesses` | {'int': 7189} |
| `execDaemonWindowPssKb` | {'int': 7189} |
| `kind` | {'str': 7189} |
| `playwrightServerPssKb` | {'int': 7189} |
| `playwrightWorkerPssKb` | {'int': 7189} |
| `sandHostPssKb` | {'int': 7189} |
| `sessionSyncPssKb` | {'int': 7189} |
| `supervisorPssKb` | {'int': 7189} |
| `uaGovernorPssKb` | {'int': 7189} |
| `unrecognizedNodeProcesses` | {'int': 7189} |
| `unrecognizedNodePssKb` | {'int': 7189} |
| `webBotAuthPssKb` | {'int': 7189} |
| `windowRouterPssKb` | {'int': 7189} |
| `xfcePanelPssKb` | {'int': 7189} |
| `xvfbPssKb` | {'int': 7189} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1588} |
| `kind` | {'str': 1588} |
| `source` | {'str': 1588} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7189 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
