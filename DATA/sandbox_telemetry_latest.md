# sandbox_telemetry_parse — 2026-12-14 16:09:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1721017 lines=3798
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1681 |
| `process_role_sample` | 1681 |
| `store_fuse_start` | 428 |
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
| `chromeBrowserPssKb` | {'int': 1681} |
| `chromeGpuPssKb` | {'int': 1681} |
| `chromeOtherPssKb` | {'int': 1681} |
| `chromeProcesses` | {'int': 1681} |
| `chromeProfiles` | {'int': 1681} |
| `chromeRendererMaxPssKb` | {'int': 1681} |
| `chromeRendererPssKb` | {'int': 1681} |
| `chromeRenderers` | {'int': 1681} |
| `chromeTabs` | {'int': 1681} |
| `chromeTabsProbedProfiles` | {'int': 1681} |
| `chromeUtilityPssKb` | {'int': 1681} |
| `desktopPssKb` | {'int': 1681} |
| `hostPssKb` | {'int': 1681} |
| `kind` | {'str': 1681} |
| `memAvailableKb` | {'int': 1681} |
| `memTotalKb` | {'int': 1681} |
| `otherPssKb` | {'int': 1681} |
| `processes` | {'int': 1681} |
| `pssFallbackProcesses` | {'int': 1681} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1681} |
| `boundedLogPssKb` | {'int': 1681} |
| `boxNodeOtherPssKb` | {'int': 1681} |
| `cookiePersistPssKb` | {'int': 1681} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1681} |
| `execDaemonWindowProcesses` | {'int': 1681} |
| `execDaemonWindowPssKb` | {'int': 1681} |
| `kind` | {'str': 1681} |
| `playwrightServerPssKb` | {'int': 1681} |
| `playwrightWorkerPssKb` | {'int': 1681} |
| `sandHostPssKb` | {'int': 1681} |
| `sessionSyncPssKb` | {'int': 1681} |
| `supervisorPssKb` | {'int': 1681} |
| `uaGovernorPssKb` | {'int': 1681} |
| `unrecognizedNodeProcesses` | {'int': 1681} |
| `unrecognizedNodePssKb` | {'int': 1681} |
| `webBotAuthPssKb` | {'int': 1681} |
| `windowRouterPssKb` | {'int': 1681} |
| `xfcePanelPssKb` | {'int': 1681} |
| `xvfbPssKb` | {'int': 1681} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 428} |
| `kind` | {'str': 428} |
| `source` | {'str': 428} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1681 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
