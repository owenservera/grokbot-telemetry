# sandbox_telemetry_parse — 2026-12-22 01:23:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7099821 lines=15395
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6928 |
| `process_role_sample` | 6928 |
| `store_fuse_start` | 1527 |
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
| `chromeBrowserPssKb` | {'int': 6928} |
| `chromeGpuPssKb` | {'int': 6928} |
| `chromeOtherPssKb` | {'int': 6928} |
| `chromeProcesses` | {'int': 6928} |
| `chromeProfiles` | {'int': 6928} |
| `chromeRendererMaxPssKb` | {'int': 6928} |
| `chromeRendererPssKb` | {'int': 6928} |
| `chromeRenderers` | {'int': 6928} |
| `chromeTabs` | {'int': 6928} |
| `chromeTabsProbedProfiles` | {'int': 6928} |
| `chromeUtilityPssKb` | {'int': 6928} |
| `desktopPssKb` | {'int': 6928} |
| `hostPssKb` | {'int': 6928} |
| `kind` | {'str': 6928} |
| `memAvailableKb` | {'int': 6928} |
| `memTotalKb` | {'int': 6928} |
| `otherPssKb` | {'int': 6928} |
| `processes` | {'int': 6928} |
| `pssFallbackProcesses` | {'int': 6928} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6928} |
| `boundedLogPssKb` | {'int': 6928} |
| `boxNodeOtherPssKb` | {'int': 6928} |
| `cookiePersistPssKb` | {'int': 6928} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6928} |
| `execDaemonWindowProcesses` | {'int': 6928} |
| `execDaemonWindowPssKb` | {'int': 6928} |
| `kind` | {'str': 6928} |
| `playwrightServerPssKb` | {'int': 6928} |
| `playwrightWorkerPssKb` | {'int': 6928} |
| `sandHostPssKb` | {'int': 6928} |
| `sessionSyncPssKb` | {'int': 6928} |
| `supervisorPssKb` | {'int': 6928} |
| `uaGovernorPssKb` | {'int': 6928} |
| `unrecognizedNodeProcesses` | {'int': 6928} |
| `unrecognizedNodePssKb` | {'int': 6928} |
| `webBotAuthPssKb` | {'int': 6928} |
| `windowRouterPssKb` | {'int': 6928} |
| `xfcePanelPssKb` | {'int': 6928} |
| `xvfbPssKb` | {'int': 6928} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1527} |
| `kind` | {'str': 1527} |
| `source` | {'str': 1527} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6928 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
