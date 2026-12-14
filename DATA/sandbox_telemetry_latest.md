# sandbox_telemetry_parse — 2026-12-14 19:34:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1865056 lines=4112
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1821 |
| `process_role_sample` | 1821 |
| `store_fuse_start` | 462 |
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
| `chromeBrowserPssKb` | {'int': 1821} |
| `chromeGpuPssKb` | {'int': 1821} |
| `chromeOtherPssKb` | {'int': 1821} |
| `chromeProcesses` | {'int': 1821} |
| `chromeProfiles` | {'int': 1821} |
| `chromeRendererMaxPssKb` | {'int': 1821} |
| `chromeRendererPssKb` | {'int': 1821} |
| `chromeRenderers` | {'int': 1821} |
| `chromeTabs` | {'int': 1821} |
| `chromeTabsProbedProfiles` | {'int': 1821} |
| `chromeUtilityPssKb` | {'int': 1821} |
| `desktopPssKb` | {'int': 1821} |
| `hostPssKb` | {'int': 1821} |
| `kind` | {'str': 1821} |
| `memAvailableKb` | {'int': 1821} |
| `memTotalKb` | {'int': 1821} |
| `otherPssKb` | {'int': 1821} |
| `processes` | {'int': 1821} |
| `pssFallbackProcesses` | {'int': 1821} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1821} |
| `boundedLogPssKb` | {'int': 1821} |
| `boxNodeOtherPssKb` | {'int': 1821} |
| `cookiePersistPssKb` | {'int': 1821} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1821} |
| `execDaemonWindowProcesses` | {'int': 1821} |
| `execDaemonWindowPssKb` | {'int': 1821} |
| `kind` | {'str': 1821} |
| `playwrightServerPssKb` | {'int': 1821} |
| `playwrightWorkerPssKb` | {'int': 1821} |
| `sandHostPssKb` | {'int': 1821} |
| `sessionSyncPssKb` | {'int': 1821} |
| `supervisorPssKb` | {'int': 1821} |
| `uaGovernorPssKb` | {'int': 1821} |
| `unrecognizedNodeProcesses` | {'int': 1821} |
| `unrecognizedNodePssKb` | {'int': 1821} |
| `webBotAuthPssKb` | {'int': 1821} |
| `windowRouterPssKb` | {'int': 1821} |
| `xfcePanelPssKb` | {'int': 1821} |
| `xvfbPssKb` | {'int': 1821} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 462} |
| `kind` | {'str': 462} |
| `source` | {'str': 462} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1821 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
