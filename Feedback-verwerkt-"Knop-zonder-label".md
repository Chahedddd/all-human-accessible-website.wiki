Feedback van Joost. Ik begreep de feedback niet zo goed, dus heb even gevraagd wat hij er mee bedoelde. Hij bedoelde dat ik geen `<aria-label>` heb toegevoegd waar nodig. Dit heb ik toegepast bij meerdere buttons.

Er is een <button>-element zonder label. Er zijn de volgende oplossingen.

Gebruik een label-element met daarin de tekstbeschrijving van de knop en het button-element zelf.
Geef het button-element een id-attribuut en plaats een label met in het attribuut for dezelfde waarde als in het id-attribuut van de knop.




***

`<button type="button" aria-label="search">
                    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M17.8889 17.9037L21.5847 21.5995M20.4172 11.4C20.4172 13.7868 19.469 16.0759 17.7812 17.7637C16.0935 19.4514 13.8044 20.3996 11.4176 20.3996C9.03073 20.3996 6.74164 19.4514 5.05389 17.7637C3.36614 16.0759 2.41797 13.7868 2.41797 11.4C2.41797 9.01315 3.36614 6.72407 5.05389 5.03631C6.74164 3.34856 9.03073 2.40039 11.4176 2.40039C13.8044 2.40039 16.0935 3.34856 17.7812 5.03631C19.469 6.72407 20.4172 9.01315 20.4172 11.4Z" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" stroke="#494949"/>
                    </svg>
                </button>`

`<div class="card-action">
                            <button type="button" aria-label="bookmark">
                                 <!-- Webinar Bookmark SVG -->
                                <svg width="17" height="20" viewBox="0 0 17 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M8.24549 17.6689L3.2982 19.7892C2.51291 20.1229 1.76689 20.0593 1.06014 19.5984C0.353378 19.1374 0 18.4844 0 17.6395V2.35586C0 1.708 0.230874 1.15358 0.692621 0.692622C1.15437 0.231659 1.70878 0.000785285 2.35586 0H14.1351C14.783 0 15.3378 0.230874 15.7995 0.692622C16.2613 1.15437 16.4918 1.70878 16.491 2.35586V17.6395C16.491 18.4837 16.1376 19.1366 15.4309 19.5984C14.7241 20.0601 13.9781 20.1237 13.1928 19.7892L8.24549 17.6689ZM8.24549 15.0775L14.1351 17.61V2.35586H2.35586V17.61L8.24549 15.0775ZM8.24549 2.35586H2.35586H14.1351H8.24549Z" fill="#A9A9A9"/>
                                </svg>
                            </button>`

`<button type="button" aria-label="more options">
                                <!-- Webinar More Options SVG -->
                                <svg width="6" height="24" viewBox="0 0 6 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="2.93359" cy="5.125" r="2" fill="#C2C2C2"/><circle cx="2.93359" cy="12.125" r="2" fill="#C2C2C2"/><ellipse cx="2.93359" cy="19" rx="2" ry="1.875" fill="#C2C2C2"/>
                                </svg>
                            </button>`