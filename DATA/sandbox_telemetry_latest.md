# sandbox_telemetry_parse — 2026-12-14 20:12:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1889747 lines=4166
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1845 |
| `process_role_sample` | 1845 |
| `store_fuse_start` | 468 |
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
| `chromeBrowserPssKb` | {'int': 1845} |
| `chromeGpuPssKb` | {'int': 1845} |
| `chromeOtherPssKb` | {'int': 1845} |
| `chromeProcesses` | {'int': 1845} |
| `chromeProfiles` | {'int': 1845} |
| `chromeRendererMaxPssKb` | {'int': 1845} |
| `chromeRendererPssKb` | {'int': 1845} |
| `chromeRenderers` | {'int': 1845} |
| `chromeTabs` | {'int': 1845} |
| `chromeTabsProbedProfiles` | {'int': 1845} |
| `chromeUtilityPssKb` | {'int': 1845} |
| `desktopPssKb` | {'int': 1845} |
| `hostPssKb` | {'int': 1845} |
| `kind` | {'str': 1845} |
| `memAvailableKb` | {'int': 1845} |
| `memTotalKb` | {'int': 1845} |
| `otherPssKb` | {'int': 1845} |
| `processes` | {'int': 1845} |
| `pssFallbackProcesses` | {'int': 1845} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1845} |
| `boundedLogPssKb` | {'int': 1845} |
| `boxNodeOtherPssKb` | {'int': 1845} |
| `cookiePersistPssKb` | {'int': 1845} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1845} |
| `execDaemonWindowProcesses` | {'int': 1845} |
| `execDaemonWindowPssKb` | {'int': 1845} |
| `kind` | {'str': 1845} |
| `playwrightServerPssKb` | {'int': 1845} |
| `playwrightWorkerPssKb` | {'int': 1845} |
| `sandHostPssKb` | {'int': 1845} |
| `sessionSyncPssKb` | {'int': 1845} |
| `supervisorPssKb` | {'int': 1845} |
| `uaGovernorPssKb` | {'int': 1845} |
| `unrecognizedNodeProcesses` | {'int': 1845} |
| `unrecognizedNodePssKb` | {'int': 1845} |
| `webBotAuthPssKb` | {'int': 1845} |
| `windowRouterPssKb` | {'int': 1845} |
| `xfcePanelPssKb` | {'int': 1845} |
| `xvfbPssKb` | {'int': 1845} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 468} |
| `kind` | {'str': 468} |
| `source` | {'str': 468} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1845 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
