# sandbox_telemetry_parse — 2026-12-18 13:01:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5819930 lines=12624
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5676 |
| `process_role_sample` | 5676 |
| `store_fuse_start` | 1262 |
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
| `chromeBrowserPssKb` | {'int': 5676} |
| `chromeGpuPssKb` | {'int': 5676} |
| `chromeOtherPssKb` | {'int': 5676} |
| `chromeProcesses` | {'int': 5676} |
| `chromeProfiles` | {'int': 5676} |
| `chromeRendererMaxPssKb` | {'int': 5676} |
| `chromeRendererPssKb` | {'int': 5676} |
| `chromeRenderers` | {'int': 5676} |
| `chromeTabs` | {'int': 5676} |
| `chromeTabsProbedProfiles` | {'int': 5676} |
| `chromeUtilityPssKb` | {'int': 5676} |
| `desktopPssKb` | {'int': 5676} |
| `hostPssKb` | {'int': 5676} |
| `kind` | {'str': 5676} |
| `memAvailableKb` | {'int': 5676} |
| `memTotalKb` | {'int': 5676} |
| `otherPssKb` | {'int': 5676} |
| `processes` | {'int': 5676} |
| `pssFallbackProcesses` | {'int': 5676} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5676} |
| `boundedLogPssKb` | {'int': 5676} |
| `boxNodeOtherPssKb` | {'int': 5676} |
| `cookiePersistPssKb` | {'int': 5676} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5676} |
| `execDaemonWindowProcesses` | {'int': 5676} |
| `execDaemonWindowPssKb` | {'int': 5676} |
| `kind` | {'str': 5676} |
| `playwrightServerPssKb` | {'int': 5676} |
| `playwrightWorkerPssKb` | {'int': 5676} |
| `sandHostPssKb` | {'int': 5676} |
| `sessionSyncPssKb` | {'int': 5676} |
| `supervisorPssKb` | {'int': 5676} |
| `uaGovernorPssKb` | {'int': 5676} |
| `unrecognizedNodeProcesses` | {'int': 5676} |
| `unrecognizedNodePssKb` | {'int': 5676} |
| `webBotAuthPssKb` | {'int': 5676} |
| `windowRouterPssKb` | {'int': 5676} |
| `xfcePanelPssKb` | {'int': 5676} |
| `xvfbPssKb` | {'int': 5676} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1262} |
| `kind` | {'str': 1262} |
| `source` | {'str': 1262} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5676 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
