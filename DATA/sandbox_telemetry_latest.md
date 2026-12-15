# sandbox_telemetry_parse — 2026-12-15 02:54:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2177884 lines=4785
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2126 |
| `process_role_sample` | 2126 |
| `store_fuse_start` | 525 |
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
| `chromeBrowserPssKb` | {'int': 2126} |
| `chromeGpuPssKb` | {'int': 2126} |
| `chromeOtherPssKb` | {'int': 2126} |
| `chromeProcesses` | {'int': 2126} |
| `chromeProfiles` | {'int': 2126} |
| `chromeRendererMaxPssKb` | {'int': 2126} |
| `chromeRendererPssKb` | {'int': 2126} |
| `chromeRenderers` | {'int': 2126} |
| `chromeTabs` | {'int': 2126} |
| `chromeTabsProbedProfiles` | {'int': 2126} |
| `chromeUtilityPssKb` | {'int': 2126} |
| `desktopPssKb` | {'int': 2126} |
| `hostPssKb` | {'int': 2126} |
| `kind` | {'str': 2126} |
| `memAvailableKb` | {'int': 2126} |
| `memTotalKb` | {'int': 2126} |
| `otherPssKb` | {'int': 2126} |
| `processes` | {'int': 2126} |
| `pssFallbackProcesses` | {'int': 2126} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2126} |
| `boundedLogPssKb` | {'int': 2126} |
| `boxNodeOtherPssKb` | {'int': 2126} |
| `cookiePersistPssKb` | {'int': 2126} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2126} |
| `execDaemonWindowProcesses` | {'int': 2126} |
| `execDaemonWindowPssKb` | {'int': 2126} |
| `kind` | {'str': 2126} |
| `playwrightServerPssKb` | {'int': 2126} |
| `playwrightWorkerPssKb` | {'int': 2126} |
| `sandHostPssKb` | {'int': 2126} |
| `sessionSyncPssKb` | {'int': 2126} |
| `supervisorPssKb` | {'int': 2126} |
| `uaGovernorPssKb` | {'int': 2126} |
| `unrecognizedNodeProcesses` | {'int': 2126} |
| `unrecognizedNodePssKb` | {'int': 2126} |
| `webBotAuthPssKb` | {'int': 2126} |
| `windowRouterPssKb` | {'int': 2126} |
| `xfcePanelPssKb` | {'int': 2126} |
| `xvfbPssKb` | {'int': 2126} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 525} |
| `kind` | {'str': 525} |
| `source` | {'str': 525} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2126 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
