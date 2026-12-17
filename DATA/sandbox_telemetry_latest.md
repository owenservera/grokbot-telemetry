# sandbox_telemetry_parse — 2026-12-17 08:54:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4576417 lines=9947
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4462 |
| `process_role_sample` | 4462 |
| `store_fuse_start` | 1013 |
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
| `chromeBrowserPssKb` | {'int': 4462} |
| `chromeGpuPssKb` | {'int': 4462} |
| `chromeOtherPssKb` | {'int': 4462} |
| `chromeProcesses` | {'int': 4462} |
| `chromeProfiles` | {'int': 4462} |
| `chromeRendererMaxPssKb` | {'int': 4462} |
| `chromeRendererPssKb` | {'int': 4462} |
| `chromeRenderers` | {'int': 4462} |
| `chromeTabs` | {'int': 4462} |
| `chromeTabsProbedProfiles` | {'int': 4462} |
| `chromeUtilityPssKb` | {'int': 4462} |
| `desktopPssKb` | {'int': 4462} |
| `hostPssKb` | {'int': 4462} |
| `kind` | {'str': 4462} |
| `memAvailableKb` | {'int': 4462} |
| `memTotalKb` | {'int': 4462} |
| `otherPssKb` | {'int': 4462} |
| `processes` | {'int': 4462} |
| `pssFallbackProcesses` | {'int': 4462} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4462} |
| `boundedLogPssKb` | {'int': 4462} |
| `boxNodeOtherPssKb` | {'int': 4462} |
| `cookiePersistPssKb` | {'int': 4462} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4462} |
| `execDaemonWindowProcesses` | {'int': 4462} |
| `execDaemonWindowPssKb` | {'int': 4462} |
| `kind` | {'str': 4462} |
| `playwrightServerPssKb` | {'int': 4462} |
| `playwrightWorkerPssKb` | {'int': 4462} |
| `sandHostPssKb` | {'int': 4462} |
| `sessionSyncPssKb` | {'int': 4462} |
| `supervisorPssKb` | {'int': 4462} |
| `uaGovernorPssKb` | {'int': 4462} |
| `unrecognizedNodeProcesses` | {'int': 4462} |
| `unrecognizedNodePssKb` | {'int': 4462} |
| `webBotAuthPssKb` | {'int': 4462} |
| `windowRouterPssKb` | {'int': 4462} |
| `xfcePanelPssKb` | {'int': 4462} |
| `xvfbPssKb` | {'int': 4462} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1013} |
| `kind` | {'str': 1013} |
| `source` | {'str': 1013} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4462 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
