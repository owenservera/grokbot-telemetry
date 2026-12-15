# sandbox_telemetry_parse — 2026-12-15 01:50:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2132764 lines=4688
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2082 |
| `process_role_sample` | 2082 |
| `store_fuse_start` | 516 |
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
| `chromeBrowserPssKb` | {'int': 2082} |
| `chromeGpuPssKb` | {'int': 2082} |
| `chromeOtherPssKb` | {'int': 2082} |
| `chromeProcesses` | {'int': 2082} |
| `chromeProfiles` | {'int': 2082} |
| `chromeRendererMaxPssKb` | {'int': 2082} |
| `chromeRendererPssKb` | {'int': 2082} |
| `chromeRenderers` | {'int': 2082} |
| `chromeTabs` | {'int': 2082} |
| `chromeTabsProbedProfiles` | {'int': 2082} |
| `chromeUtilityPssKb` | {'int': 2082} |
| `desktopPssKb` | {'int': 2082} |
| `hostPssKb` | {'int': 2082} |
| `kind` | {'str': 2082} |
| `memAvailableKb` | {'int': 2082} |
| `memTotalKb` | {'int': 2082} |
| `otherPssKb` | {'int': 2082} |
| `processes` | {'int': 2082} |
| `pssFallbackProcesses` | {'int': 2082} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2082} |
| `boundedLogPssKb` | {'int': 2082} |
| `boxNodeOtherPssKb` | {'int': 2082} |
| `cookiePersistPssKb` | {'int': 2082} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2082} |
| `execDaemonWindowProcesses` | {'int': 2082} |
| `execDaemonWindowPssKb` | {'int': 2082} |
| `kind` | {'str': 2082} |
| `playwrightServerPssKb` | {'int': 2082} |
| `playwrightWorkerPssKb` | {'int': 2082} |
| `sandHostPssKb` | {'int': 2082} |
| `sessionSyncPssKb` | {'int': 2082} |
| `supervisorPssKb` | {'int': 2082} |
| `uaGovernorPssKb` | {'int': 2082} |
| `unrecognizedNodeProcesses` | {'int': 2082} |
| `unrecognizedNodePssKb` | {'int': 2082} |
| `webBotAuthPssKb` | {'int': 2082} |
| `windowRouterPssKb` | {'int': 2082} |
| `xfcePanelPssKb` | {'int': 2082} |
| `xvfbPssKb` | {'int': 2082} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 516} |
| `kind` | {'str': 516} |
| `source` | {'str': 516} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2082 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
