# sandbox_telemetry_parse — 2026-12-18 10:20:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5706152 lines=12375
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5565 |
| `process_role_sample` | 5565 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5565} |
| `chromeGpuPssKb` | {'int': 5565} |
| `chromeOtherPssKb` | {'int': 5565} |
| `chromeProcesses` | {'int': 5565} |
| `chromeProfiles` | {'int': 5565} |
| `chromeRendererMaxPssKb` | {'int': 5565} |
| `chromeRendererPssKb` | {'int': 5565} |
| `chromeRenderers` | {'int': 5565} |
| `chromeTabs` | {'int': 5565} |
| `chromeTabsProbedProfiles` | {'int': 5565} |
| `chromeUtilityPssKb` | {'int': 5565} |
| `desktopPssKb` | {'int': 5565} |
| `hostPssKb` | {'int': 5565} |
| `kind` | {'str': 5565} |
| `memAvailableKb` | {'int': 5565} |
| `memTotalKb` | {'int': 5565} |
| `otherPssKb` | {'int': 5565} |
| `processes` | {'int': 5565} |
| `pssFallbackProcesses` | {'int': 5565} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5565} |
| `boundedLogPssKb` | {'int': 5565} |
| `boxNodeOtherPssKb` | {'int': 5565} |
| `cookiePersistPssKb` | {'int': 5565} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5565} |
| `execDaemonWindowProcesses` | {'int': 5565} |
| `execDaemonWindowPssKb` | {'int': 5565} |
| `kind` | {'str': 5565} |
| `playwrightServerPssKb` | {'int': 5565} |
| `playwrightWorkerPssKb` | {'int': 5565} |
| `sandHostPssKb` | {'int': 5565} |
| `sessionSyncPssKb` | {'int': 5565} |
| `supervisorPssKb` | {'int': 5565} |
| `uaGovernorPssKb` | {'int': 5565} |
| `unrecognizedNodeProcesses` | {'int': 5565} |
| `unrecognizedNodePssKb` | {'int': 5565} |
| `webBotAuthPssKb` | {'int': 5565} |
| `windowRouterPssKb` | {'int': 5565} |
| `xfcePanelPssKb` | {'int': 5565} |
| `xvfbPssKb` | {'int': 5565} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5565 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
