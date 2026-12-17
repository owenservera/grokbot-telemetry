# sandbox_telemetry_parse — 2026-12-17 22:05:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5169881 lines=11225
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5040 |
| `process_role_sample` | 5040 |
| `store_fuse_start` | 1135 |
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
| `chromeBrowserPssKb` | {'int': 5040} |
| `chromeGpuPssKb` | {'int': 5040} |
| `chromeOtherPssKb` | {'int': 5040} |
| `chromeProcesses` | {'int': 5040} |
| `chromeProfiles` | {'int': 5040} |
| `chromeRendererMaxPssKb` | {'int': 5040} |
| `chromeRendererPssKb` | {'int': 5040} |
| `chromeRenderers` | {'int': 5040} |
| `chromeTabs` | {'int': 5040} |
| `chromeTabsProbedProfiles` | {'int': 5040} |
| `chromeUtilityPssKb` | {'int': 5040} |
| `desktopPssKb` | {'int': 5040} |
| `hostPssKb` | {'int': 5040} |
| `kind` | {'str': 5040} |
| `memAvailableKb` | {'int': 5040} |
| `memTotalKb` | {'int': 5040} |
| `otherPssKb` | {'int': 5040} |
| `processes` | {'int': 5040} |
| `pssFallbackProcesses` | {'int': 5040} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5040} |
| `boundedLogPssKb` | {'int': 5040} |
| `boxNodeOtherPssKb` | {'int': 5040} |
| `cookiePersistPssKb` | {'int': 5040} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5040} |
| `execDaemonWindowProcesses` | {'int': 5040} |
| `execDaemonWindowPssKb` | {'int': 5040} |
| `kind` | {'str': 5040} |
| `playwrightServerPssKb` | {'int': 5040} |
| `playwrightWorkerPssKb` | {'int': 5040} |
| `sandHostPssKb` | {'int': 5040} |
| `sessionSyncPssKb` | {'int': 5040} |
| `supervisorPssKb` | {'int': 5040} |
| `uaGovernorPssKb` | {'int': 5040} |
| `unrecognizedNodeProcesses` | {'int': 5040} |
| `unrecognizedNodePssKb` | {'int': 5040} |
| `webBotAuthPssKb` | {'int': 5040} |
| `windowRouterPssKb` | {'int': 5040} |
| `xfcePanelPssKb` | {'int': 5040} |
| `xvfbPssKb` | {'int': 5040} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1135} |
| `kind` | {'str': 1135} |
| `source` | {'str': 1135} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5040 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
