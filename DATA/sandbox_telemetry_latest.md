# sandbox_telemetry_parse — 2026-12-23 01:06:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8065170 lines=17501
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7867 |
| `process_role_sample` | 7867 |
| `store_fuse_start` | 1755 |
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
| `chromeBrowserPssKb` | {'int': 7867} |
| `chromeGpuPssKb` | {'int': 7867} |
| `chromeOtherPssKb` | {'int': 7867} |
| `chromeProcesses` | {'int': 7867} |
| `chromeProfiles` | {'int': 7867} |
| `chromeRendererMaxPssKb` | {'int': 7867} |
| `chromeRendererPssKb` | {'int': 7867} |
| `chromeRenderers` | {'int': 7867} |
| `chromeTabs` | {'int': 7867} |
| `chromeTabsProbedProfiles` | {'int': 7867} |
| `chromeUtilityPssKb` | {'int': 7867} |
| `desktopPssKb` | {'int': 7867} |
| `hostPssKb` | {'int': 7867} |
| `kind` | {'str': 7867} |
| `memAvailableKb` | {'int': 7867} |
| `memTotalKb` | {'int': 7867} |
| `otherPssKb` | {'int': 7867} |
| `processes` | {'int': 7867} |
| `pssFallbackProcesses` | {'int': 7867} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7867} |
| `boundedLogPssKb` | {'int': 7867} |
| `boxNodeOtherPssKb` | {'int': 7867} |
| `cookiePersistPssKb` | {'int': 7867} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7867} |
| `execDaemonWindowProcesses` | {'int': 7867} |
| `execDaemonWindowPssKb` | {'int': 7867} |
| `kind` | {'str': 7867} |
| `playwrightServerPssKb` | {'int': 7867} |
| `playwrightWorkerPssKb` | {'int': 7867} |
| `sandHostPssKb` | {'int': 7867} |
| `sessionSyncPssKb` | {'int': 7867} |
| `supervisorPssKb` | {'int': 7867} |
| `uaGovernorPssKb` | {'int': 7867} |
| `unrecognizedNodeProcesses` | {'int': 7867} |
| `unrecognizedNodePssKb` | {'int': 7867} |
| `webBotAuthPssKb` | {'int': 7867} |
| `windowRouterPssKb` | {'int': 7867} |
| `xfcePanelPssKb` | {'int': 7867} |
| `xvfbPssKb` | {'int': 7867} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1755} |
| `kind` | {'str': 1755} |
| `source` | {'str': 1755} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7867 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
