# sandbox_telemetry_parse — 2026-12-19 03:17:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6417210 lines=13923
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6260 |
| `process_role_sample` | 6260 |
| `store_fuse_start` | 1393 |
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
| `chromeBrowserPssKb` | {'int': 6260} |
| `chromeGpuPssKb` | {'int': 6260} |
| `chromeOtherPssKb` | {'int': 6260} |
| `chromeProcesses` | {'int': 6260} |
| `chromeProfiles` | {'int': 6260} |
| `chromeRendererMaxPssKb` | {'int': 6260} |
| `chromeRendererPssKb` | {'int': 6260} |
| `chromeRenderers` | {'int': 6260} |
| `chromeTabs` | {'int': 6260} |
| `chromeTabsProbedProfiles` | {'int': 6260} |
| `chromeUtilityPssKb` | {'int': 6260} |
| `desktopPssKb` | {'int': 6260} |
| `hostPssKb` | {'int': 6260} |
| `kind` | {'str': 6260} |
| `memAvailableKb` | {'int': 6260} |
| `memTotalKb` | {'int': 6260} |
| `otherPssKb` | {'int': 6260} |
| `processes` | {'int': 6260} |
| `pssFallbackProcesses` | {'int': 6260} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6260} |
| `boundedLogPssKb` | {'int': 6260} |
| `boxNodeOtherPssKb` | {'int': 6260} |
| `cookiePersistPssKb` | {'int': 6260} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6260} |
| `execDaemonWindowProcesses` | {'int': 6260} |
| `execDaemonWindowPssKb` | {'int': 6260} |
| `kind` | {'str': 6260} |
| `playwrightServerPssKb` | {'int': 6260} |
| `playwrightWorkerPssKb` | {'int': 6260} |
| `sandHostPssKb` | {'int': 6260} |
| `sessionSyncPssKb` | {'int': 6260} |
| `supervisorPssKb` | {'int': 6260} |
| `uaGovernorPssKb` | {'int': 6260} |
| `unrecognizedNodeProcesses` | {'int': 6260} |
| `unrecognizedNodePssKb` | {'int': 6260} |
| `webBotAuthPssKb` | {'int': 6260} |
| `windowRouterPssKb` | {'int': 6260} |
| `xfcePanelPssKb` | {'int': 6260} |
| `xvfbPssKb` | {'int': 6260} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1393} |
| `kind` | {'str': 1393} |
| `source` | {'str': 1393} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6260 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
