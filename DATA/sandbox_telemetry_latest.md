# sandbox_telemetry_parse — 2026-12-18 08:37:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5632766 lines=12218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5493 |
| `process_role_sample` | 5493 |
| `store_fuse_start` | 1222 |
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
| `chromeBrowserPssKb` | {'int': 5493} |
| `chromeGpuPssKb` | {'int': 5493} |
| `chromeOtherPssKb` | {'int': 5493} |
| `chromeProcesses` | {'int': 5493} |
| `chromeProfiles` | {'int': 5493} |
| `chromeRendererMaxPssKb` | {'int': 5493} |
| `chromeRendererPssKb` | {'int': 5493} |
| `chromeRenderers` | {'int': 5493} |
| `chromeTabs` | {'int': 5493} |
| `chromeTabsProbedProfiles` | {'int': 5493} |
| `chromeUtilityPssKb` | {'int': 5493} |
| `desktopPssKb` | {'int': 5493} |
| `hostPssKb` | {'int': 5493} |
| `kind` | {'str': 5493} |
| `memAvailableKb` | {'int': 5493} |
| `memTotalKb` | {'int': 5493} |
| `otherPssKb` | {'int': 5493} |
| `processes` | {'int': 5493} |
| `pssFallbackProcesses` | {'int': 5493} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5493} |
| `boundedLogPssKb` | {'int': 5493} |
| `boxNodeOtherPssKb` | {'int': 5493} |
| `cookiePersistPssKb` | {'int': 5493} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5493} |
| `execDaemonWindowProcesses` | {'int': 5493} |
| `execDaemonWindowPssKb` | {'int': 5493} |
| `kind` | {'str': 5493} |
| `playwrightServerPssKb` | {'int': 5493} |
| `playwrightWorkerPssKb` | {'int': 5493} |
| `sandHostPssKb` | {'int': 5493} |
| `sessionSyncPssKb` | {'int': 5493} |
| `supervisorPssKb` | {'int': 5493} |
| `uaGovernorPssKb` | {'int': 5493} |
| `unrecognizedNodeProcesses` | {'int': 5493} |
| `unrecognizedNodePssKb` | {'int': 5493} |
| `webBotAuthPssKb` | {'int': 5493} |
| `windowRouterPssKb` | {'int': 5493} |
| `xfcePanelPssKb` | {'int': 5493} |
| `xvfbPssKb` | {'int': 5493} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1222} |
| `kind` | {'str': 1222} |
| `source` | {'str': 1222} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5493 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
