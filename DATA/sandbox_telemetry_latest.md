# sandbox_telemetry_parse — 2026-12-22 05:03:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7257316 lines=15738
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7082 |
| `process_role_sample` | 7082 |
| `store_fuse_start` | 1562 |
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
| `chromeBrowserPssKb` | {'int': 7082} |
| `chromeGpuPssKb` | {'int': 7082} |
| `chromeOtherPssKb` | {'int': 7082} |
| `chromeProcesses` | {'int': 7082} |
| `chromeProfiles` | {'int': 7082} |
| `chromeRendererMaxPssKb` | {'int': 7082} |
| `chromeRendererPssKb` | {'int': 7082} |
| `chromeRenderers` | {'int': 7082} |
| `chromeTabs` | {'int': 7082} |
| `chromeTabsProbedProfiles` | {'int': 7082} |
| `chromeUtilityPssKb` | {'int': 7082} |
| `desktopPssKb` | {'int': 7082} |
| `hostPssKb` | {'int': 7082} |
| `kind` | {'str': 7082} |
| `memAvailableKb` | {'int': 7082} |
| `memTotalKb` | {'int': 7082} |
| `otherPssKb` | {'int': 7082} |
| `processes` | {'int': 7082} |
| `pssFallbackProcesses` | {'int': 7082} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7082} |
| `boundedLogPssKb` | {'int': 7082} |
| `boxNodeOtherPssKb` | {'int': 7082} |
| `cookiePersistPssKb` | {'int': 7082} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7082} |
| `execDaemonWindowProcesses` | {'int': 7082} |
| `execDaemonWindowPssKb` | {'int': 7082} |
| `kind` | {'str': 7082} |
| `playwrightServerPssKb` | {'int': 7082} |
| `playwrightWorkerPssKb` | {'int': 7082} |
| `sandHostPssKb` | {'int': 7082} |
| `sessionSyncPssKb` | {'int': 7082} |
| `supervisorPssKb` | {'int': 7082} |
| `uaGovernorPssKb` | {'int': 7082} |
| `unrecognizedNodeProcesses` | {'int': 7082} |
| `unrecognizedNodePssKb` | {'int': 7082} |
| `webBotAuthPssKb` | {'int': 7082} |
| `windowRouterPssKb` | {'int': 7082} |
| `xfcePanelPssKb` | {'int': 7082} |
| `xvfbPssKb` | {'int': 7082} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1562} |
| `kind` | {'str': 1562} |
| `source` | {'str': 1562} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7082 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
