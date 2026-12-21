# sandbox_telemetry_parse — 2026-12-21 17:07:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6743517 lines=14628
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6579 |
| `process_role_sample` | 6579 |
| `store_fuse_start` | 1458 |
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
| `chromeBrowserPssKb` | {'int': 6579} |
| `chromeGpuPssKb` | {'int': 6579} |
| `chromeOtherPssKb` | {'int': 6579} |
| `chromeProcesses` | {'int': 6579} |
| `chromeProfiles` | {'int': 6579} |
| `chromeRendererMaxPssKb` | {'int': 6579} |
| `chromeRendererPssKb` | {'int': 6579} |
| `chromeRenderers` | {'int': 6579} |
| `chromeTabs` | {'int': 6579} |
| `chromeTabsProbedProfiles` | {'int': 6579} |
| `chromeUtilityPssKb` | {'int': 6579} |
| `desktopPssKb` | {'int': 6579} |
| `hostPssKb` | {'int': 6579} |
| `kind` | {'str': 6579} |
| `memAvailableKb` | {'int': 6579} |
| `memTotalKb` | {'int': 6579} |
| `otherPssKb` | {'int': 6579} |
| `processes` | {'int': 6579} |
| `pssFallbackProcesses` | {'int': 6579} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6579} |
| `boundedLogPssKb` | {'int': 6579} |
| `boxNodeOtherPssKb` | {'int': 6579} |
| `cookiePersistPssKb` | {'int': 6579} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6579} |
| `execDaemonWindowProcesses` | {'int': 6579} |
| `execDaemonWindowPssKb` | {'int': 6579} |
| `kind` | {'str': 6579} |
| `playwrightServerPssKb` | {'int': 6579} |
| `playwrightWorkerPssKb` | {'int': 6579} |
| `sandHostPssKb` | {'int': 6579} |
| `sessionSyncPssKb` | {'int': 6579} |
| `supervisorPssKb` | {'int': 6579} |
| `uaGovernorPssKb` | {'int': 6579} |
| `unrecognizedNodeProcesses` | {'int': 6579} |
| `unrecognizedNodePssKb` | {'int': 6579} |
| `webBotAuthPssKb` | {'int': 6579} |
| `windowRouterPssKb` | {'int': 6579} |
| `xfcePanelPssKb` | {'int': 6579} |
| `xvfbPssKb` | {'int': 6579} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1458} |
| `kind` | {'str': 1458} |
| `source` | {'str': 1458} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6579 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
