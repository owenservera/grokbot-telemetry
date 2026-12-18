# sandbox_telemetry_parse — 2026-12-18 18:51:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6052773 lines=13137
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5903 |
| `process_role_sample` | 5903 |
| `store_fuse_start` | 1321 |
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
| `chromeBrowserPssKb` | {'int': 5903} |
| `chromeGpuPssKb` | {'int': 5903} |
| `chromeOtherPssKb` | {'int': 5903} |
| `chromeProcesses` | {'int': 5903} |
| `chromeProfiles` | {'int': 5903} |
| `chromeRendererMaxPssKb` | {'int': 5903} |
| `chromeRendererPssKb` | {'int': 5903} |
| `chromeRenderers` | {'int': 5903} |
| `chromeTabs` | {'int': 5903} |
| `chromeTabsProbedProfiles` | {'int': 5903} |
| `chromeUtilityPssKb` | {'int': 5903} |
| `desktopPssKb` | {'int': 5903} |
| `hostPssKb` | {'int': 5903} |
| `kind` | {'str': 5903} |
| `memAvailableKb` | {'int': 5903} |
| `memTotalKb` | {'int': 5903} |
| `otherPssKb` | {'int': 5903} |
| `processes` | {'int': 5903} |
| `pssFallbackProcesses` | {'int': 5903} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5903} |
| `boundedLogPssKb` | {'int': 5903} |
| `boxNodeOtherPssKb` | {'int': 5903} |
| `cookiePersistPssKb` | {'int': 5903} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5903} |
| `execDaemonWindowProcesses` | {'int': 5903} |
| `execDaemonWindowPssKb` | {'int': 5903} |
| `kind` | {'str': 5903} |
| `playwrightServerPssKb` | {'int': 5903} |
| `playwrightWorkerPssKb` | {'int': 5903} |
| `sandHostPssKb` | {'int': 5903} |
| `sessionSyncPssKb` | {'int': 5903} |
| `supervisorPssKb` | {'int': 5903} |
| `uaGovernorPssKb` | {'int': 5903} |
| `unrecognizedNodeProcesses` | {'int': 5903} |
| `unrecognizedNodePssKb` | {'int': 5903} |
| `webBotAuthPssKb` | {'int': 5903} |
| `windowRouterPssKb` | {'int': 5903} |
| `xfcePanelPssKb` | {'int': 5903} |
| `xvfbPssKb` | {'int': 5903} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1321} |
| `kind` | {'str': 1321} |
| `source` | {'str': 1321} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5903 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
