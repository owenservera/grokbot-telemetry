# sandbox_telemetry_parse — 2026-12-15 18:17:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2833359 lines=6217
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2763 |
| `process_role_sample` | 2763 |
| `store_fuse_start` | 681 |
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
| `chromeBrowserPssKb` | {'int': 2763} |
| `chromeGpuPssKb` | {'int': 2763} |
| `chromeOtherPssKb` | {'int': 2763} |
| `chromeProcesses` | {'int': 2763} |
| `chromeProfiles` | {'int': 2763} |
| `chromeRendererMaxPssKb` | {'int': 2763} |
| `chromeRendererPssKb` | {'int': 2763} |
| `chromeRenderers` | {'int': 2763} |
| `chromeTabs` | {'int': 2763} |
| `chromeTabsProbedProfiles` | {'int': 2763} |
| `chromeUtilityPssKb` | {'int': 2763} |
| `desktopPssKb` | {'int': 2763} |
| `hostPssKb` | {'int': 2763} |
| `kind` | {'str': 2763} |
| `memAvailableKb` | {'int': 2763} |
| `memTotalKb` | {'int': 2763} |
| `otherPssKb` | {'int': 2763} |
| `processes` | {'int': 2763} |
| `pssFallbackProcesses` | {'int': 2763} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2763} |
| `boundedLogPssKb` | {'int': 2763} |
| `boxNodeOtherPssKb` | {'int': 2763} |
| `cookiePersistPssKb` | {'int': 2763} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2763} |
| `execDaemonWindowProcesses` | {'int': 2763} |
| `execDaemonWindowPssKb` | {'int': 2763} |
| `kind` | {'str': 2763} |
| `playwrightServerPssKb` | {'int': 2763} |
| `playwrightWorkerPssKb` | {'int': 2763} |
| `sandHostPssKb` | {'int': 2763} |
| `sessionSyncPssKb` | {'int': 2763} |
| `supervisorPssKb` | {'int': 2763} |
| `uaGovernorPssKb` | {'int': 2763} |
| `unrecognizedNodeProcesses` | {'int': 2763} |
| `unrecognizedNodePssKb` | {'int': 2763} |
| `webBotAuthPssKb` | {'int': 2763} |
| `windowRouterPssKb` | {'int': 2763} |
| `xfcePanelPssKb` | {'int': 2763} |
| `xvfbPssKb` | {'int': 2763} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 681} |
| `kind` | {'str': 681} |
| `source` | {'str': 681} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2763 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
