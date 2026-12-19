# sandbox_telemetry_parse — 2026-12-19 02:13:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6369194 lines=13819
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6213 |
| `process_role_sample` | 6213 |
| `store_fuse_start` | 1383 |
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
| `chromeBrowserPssKb` | {'int': 6213} |
| `chromeGpuPssKb` | {'int': 6213} |
| `chromeOtherPssKb` | {'int': 6213} |
| `chromeProcesses` | {'int': 6213} |
| `chromeProfiles` | {'int': 6213} |
| `chromeRendererMaxPssKb` | {'int': 6213} |
| `chromeRendererPssKb` | {'int': 6213} |
| `chromeRenderers` | {'int': 6213} |
| `chromeTabs` | {'int': 6213} |
| `chromeTabsProbedProfiles` | {'int': 6213} |
| `chromeUtilityPssKb` | {'int': 6213} |
| `desktopPssKb` | {'int': 6213} |
| `hostPssKb` | {'int': 6213} |
| `kind` | {'str': 6213} |
| `memAvailableKb` | {'int': 6213} |
| `memTotalKb` | {'int': 6213} |
| `otherPssKb` | {'int': 6213} |
| `processes` | {'int': 6213} |
| `pssFallbackProcesses` | {'int': 6213} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6213} |
| `boundedLogPssKb` | {'int': 6213} |
| `boxNodeOtherPssKb` | {'int': 6213} |
| `cookiePersistPssKb` | {'int': 6213} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6213} |
| `execDaemonWindowProcesses` | {'int': 6213} |
| `execDaemonWindowPssKb` | {'int': 6213} |
| `kind` | {'str': 6213} |
| `playwrightServerPssKb` | {'int': 6213} |
| `playwrightWorkerPssKb` | {'int': 6213} |
| `sandHostPssKb` | {'int': 6213} |
| `sessionSyncPssKb` | {'int': 6213} |
| `supervisorPssKb` | {'int': 6213} |
| `uaGovernorPssKb` | {'int': 6213} |
| `unrecognizedNodeProcesses` | {'int': 6213} |
| `unrecognizedNodePssKb` | {'int': 6213} |
| `webBotAuthPssKb` | {'int': 6213} |
| `windowRouterPssKb` | {'int': 6213} |
| `xfcePanelPssKb` | {'int': 6213} |
| `xvfbPssKb` | {'int': 6213} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1383} |
| `kind` | {'str': 1383} |
| `source` | {'str': 1383} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6213 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
