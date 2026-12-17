# sandbox_telemetry_parse — 2026-12-17 11:35:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4696082 lines=10199
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4579 |
| `process_role_sample` | 4579 |
| `store_fuse_start` | 1031 |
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
| `chromeBrowserPssKb` | {'int': 4579} |
| `chromeGpuPssKb` | {'int': 4579} |
| `chromeOtherPssKb` | {'int': 4579} |
| `chromeProcesses` | {'int': 4579} |
| `chromeProfiles` | {'int': 4579} |
| `chromeRendererMaxPssKb` | {'int': 4579} |
| `chromeRendererPssKb` | {'int': 4579} |
| `chromeRenderers` | {'int': 4579} |
| `chromeTabs` | {'int': 4579} |
| `chromeTabsProbedProfiles` | {'int': 4579} |
| `chromeUtilityPssKb` | {'int': 4579} |
| `desktopPssKb` | {'int': 4579} |
| `hostPssKb` | {'int': 4579} |
| `kind` | {'str': 4579} |
| `memAvailableKb` | {'int': 4579} |
| `memTotalKb` | {'int': 4579} |
| `otherPssKb` | {'int': 4579} |
| `processes` | {'int': 4579} |
| `pssFallbackProcesses` | {'int': 4579} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4579} |
| `boundedLogPssKb` | {'int': 4579} |
| `boxNodeOtherPssKb` | {'int': 4579} |
| `cookiePersistPssKb` | {'int': 4579} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4579} |
| `execDaemonWindowProcesses` | {'int': 4579} |
| `execDaemonWindowPssKb` | {'int': 4579} |
| `kind` | {'str': 4579} |
| `playwrightServerPssKb` | {'int': 4579} |
| `playwrightWorkerPssKb` | {'int': 4579} |
| `sandHostPssKb` | {'int': 4579} |
| `sessionSyncPssKb` | {'int': 4579} |
| `supervisorPssKb` | {'int': 4579} |
| `uaGovernorPssKb` | {'int': 4579} |
| `unrecognizedNodeProcesses` | {'int': 4579} |
| `unrecognizedNodePssKb` | {'int': 4579} |
| `webBotAuthPssKb` | {'int': 4579} |
| `windowRouterPssKb` | {'int': 4579} |
| `xfcePanelPssKb` | {'int': 4579} |
| `xvfbPssKb` | {'int': 4579} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1031} |
| `kind` | {'str': 1031} |
| `source` | {'str': 1031} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4579 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
