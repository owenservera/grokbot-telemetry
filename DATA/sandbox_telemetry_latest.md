# sandbox_telemetry_parse — 2026-12-15 04:00:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2216157 lines=4871
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2163 |
| `process_role_sample` | 2163 |
| `store_fuse_start` | 537 |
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
| `chromeBrowserPssKb` | {'int': 2163} |
| `chromeGpuPssKb` | {'int': 2163} |
| `chromeOtherPssKb` | {'int': 2163} |
| `chromeProcesses` | {'int': 2163} |
| `chromeProfiles` | {'int': 2163} |
| `chromeRendererMaxPssKb` | {'int': 2163} |
| `chromeRendererPssKb` | {'int': 2163} |
| `chromeRenderers` | {'int': 2163} |
| `chromeTabs` | {'int': 2163} |
| `chromeTabsProbedProfiles` | {'int': 2163} |
| `chromeUtilityPssKb` | {'int': 2163} |
| `desktopPssKb` | {'int': 2163} |
| `hostPssKb` | {'int': 2163} |
| `kind` | {'str': 2163} |
| `memAvailableKb` | {'int': 2163} |
| `memTotalKb` | {'int': 2163} |
| `otherPssKb` | {'int': 2163} |
| `processes` | {'int': 2163} |
| `pssFallbackProcesses` | {'int': 2163} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2163} |
| `boundedLogPssKb` | {'int': 2163} |
| `boxNodeOtherPssKb` | {'int': 2163} |
| `cookiePersistPssKb` | {'int': 2163} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2163} |
| `execDaemonWindowProcesses` | {'int': 2163} |
| `execDaemonWindowPssKb` | {'int': 2163} |
| `kind` | {'str': 2163} |
| `playwrightServerPssKb` | {'int': 2163} |
| `playwrightWorkerPssKb` | {'int': 2163} |
| `sandHostPssKb` | {'int': 2163} |
| `sessionSyncPssKb` | {'int': 2163} |
| `supervisorPssKb` | {'int': 2163} |
| `uaGovernorPssKb` | {'int': 2163} |
| `unrecognizedNodeProcesses` | {'int': 2163} |
| `unrecognizedNodePssKb` | {'int': 2163} |
| `webBotAuthPssKb` | {'int': 2163} |
| `windowRouterPssKb` | {'int': 2163} |
| `xfcePanelPssKb` | {'int': 2163} |
| `xvfbPssKb` | {'int': 2163} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 537} |
| `kind` | {'str': 537} |
| `source` | {'str': 537} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2163 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
